# Research: sources/bpf-next/security/keys/encrypted-keys/masterkey_trusted.c

Source group: `group-004196-c1da99934043`
Grouped report: `Docs/researches/groups/group-004196-c1da99934043_research.md`

## `sources/bpf-next/security/keys/encrypted-keys/masterkey_trusted.c`
- Purpose: retrieves plaintext master key bytes from the trusted-key type for use by encrypted keys.
- Important symbols: `request_trusted_key()`.
- Dependencies/config: `key_type_trusted`, `struct trusted_key_payload`, and caller-managed semaphore lifecycle.
- Integration role: trusted-key backend for `encrypted` keys when master descriptors start with `trusted:`.
- Risks/study notes: function returns with `tkey->sem` still read-locked and expects caller to `up_read()`/`key_put()`, an important ownership convention.
