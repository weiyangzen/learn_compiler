# Research: sources/bpf-next/security/keys/user_defined.c

Source group: `group-004197-9e1b14e31595`
Grouped report: `Docs/researches/groups/group-004197-9e1b14e31595_research.md`

## `sources/bpf-next/security/keys/user_defined.c`
- Purpose: implements the generic `user` key type and the write-only-from-userspace `logon` key type.
- Important symbols/config: `key_type_user`, `key_type_logon`, `user_preparse()`, `user_update()`, `user_revoke()`, `user_destroy()`, `user_read()`, `logon_vet_description()`.
- Dependencies: common key payload reservation/accounting, RCU payload replacement, and generic instantiate helpers.
- Integration role: baseline key types for arbitrary user-supplied blobs; `logon` differs mainly by omitting `.read` and vetting descriptions.
- Risks: payloads can be up to 32767 bytes and are copied wholesale; `logon` secrecy only blocks the userspace read op, not all in-kernel access paths; description vetting for `logon` is minimal and only enforces a non-empty `prefix:suffix` form.
- Study notes: this file is a good template for how ordinary key types plug into the subsystem with preparse/update/revoke/destroy/read hooks.
