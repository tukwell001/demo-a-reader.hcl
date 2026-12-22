# demo-a-reader.hcl
 A deployment job needs to read one application's credentials from HashiCorp Vault.

 # Vault Least-Privilege Policy Assessment

## Objective

Correct an overly broad HashiCorp Vault access policy so that a deployment job can read only the `demo-a` secret.

## Environment

- HashiCorp Vault development server
- Vault address: `http://127.0.0.1:8200`
- Secrets engine: KV version 2, mounted at `secret/`
- Policy name: `demo-a-reader`

## Corrected Policy

```hcl
path "secret/data/demo-a" {
  capabilities = ["read"]
}
```

## Security Decisions

The inherited policy granted `read` and `update` on `secret/data/*`. This exposed every matching secret to reading and allowed updates to existing secrets.

The corrected policy follows least privilege by granting only `read` access to `secret/data/demo-a`.

It does not grant access to `demo-b`, secret creation or modification, or ACL policy administration.

The restricted token was created with:

```bash
vault token create -policy=demo-a-reader -no-default-policy
```

## Verification Results

| Test | Expected result | Observed result |
|---|---|---|
| Create demo-a before it exists | Denied | Denied |
| Create demo-b before it exists | Denied | Denied |
| Read demo-a | Allowed | Successful |
| Read demo-b | Denied | Denied |
| Write demo-a | Denied | Denied |
| Write demo-b | Denied | Denied |
| List ACL policies | Denied | Denied |
| Read existing ACL policy | Denied | Denied |
| Create new ACL policy | Denied | Denied |
| Update existing ACL policy | Denied | Denied |
| Delete existing ACL policy | Denied | Denied |

## KV v2 Path Note

The policy uses the KV v2 API path `secret/data/demo-a`.

The CLI command uses the mount and secret name separately:

```bash
vault kv get -mount=secret demo-a
```

## Limitations

- This assessment uses a disposable development server.
- Data is stored in memory and is lost when the server stops.
- Historical versions of `demo-a` are not separately restricted by this policy.
- This setup is not intended for production deployment.
