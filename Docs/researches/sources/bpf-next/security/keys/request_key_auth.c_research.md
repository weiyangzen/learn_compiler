# Research: sources/bpf-next/security/keys/request_key_auth.c

Source group: `group-004197-9e1b14e31595`
Grouped report: `Docs/researches/groups/group-004197-9e1b14e31595_research.md`

## `sources/bpf-next/security/keys/request_key_auth.c`
- Purpose: defines the internal `.request_key_auth` key type used as an authorization token during key construction.
- Important symbols/config: `key_type_request_key_auth`, `request_key_auth_new()`, `key_get_instantiation_authkey()`, `request_key_auth_read()`, revoke/destroy RCU disposal.
- Dependencies: stores `struct request_key_auth` with target key, destination keyring, originating creds, PID, operation string, and callout info; integrates with search paths via ordinary keyrings.
- Integration role: authorizes later `instantiate`, `reject`, timeout, and security-label operations on keys under construction, and carries context for `/sbin/request-key`.
- Risks: payload lifetime is RCU-managed and split across revoke and destroy paths; nested request-key servicing reuses prior instantiation context if present; auth keys are keyed by hex target serial in their description, so lookup depends on that naming convention.
- Study notes: pair this with `keyctl_assume_authority()` and `construct_key()` to understand the full under-construction authority model.
