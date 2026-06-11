# Research: sources/bpf-next/security/keys/dh.c

Source group: `group-004196-c1da99934043`
Grouped report: `Docs/researches/groups/group-004196-c1da99934043_research.md`

## `sources/bpf-next/security/keys/dh.c`
- Purpose: implements DH shared-secret generation and optional SP800-108 CTR KDF on top of user-stored key payloads.
- Important symbols: `dh_data_from_key()` extracts key bytes from `user` keys only; `kdf_alloc()/kdf_dealloc()`; `keyctl_dh_compute_kdf()`; `__keyctl_dh_compute()` and `keyctl_dh_compute()`.
- Dependencies/config: crypto KPP/DH/KDF/hash APIs, usercopy, scatterlists, `key_type_user`, and `CONFIG_KEY_DH_OPERATIONS`.
- Integration role: backend for `KEYCTL_DH_COMPUTE`, including raw shared secret or derived output modes.
- Risks/study notes: only `user` keys are accepted for prime/base/private inputs; buffer length semantics differ between raw and KDF modes; `otherinfo` is concatenated to the DH secret before KDF, matching documented SP800-56A flow in comments.
