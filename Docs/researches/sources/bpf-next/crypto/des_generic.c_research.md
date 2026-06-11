# Research: sources/bpf-next/crypto/des_generic.c

Source group: `group-000971-9686189d5257`
Grouped report: `Docs/researches/groups/group-000971-9686189d5257_research.md`

## `sources/bpf-next/crypto/des_generic.c`
- Purpose: registers software DES and 3DES-EDE single-block cipher algorithms.
- Important symbols/configuration: `des_setkey()` and `des3_ede_setkey()` call internal key expansion helpers and translate weak-key detection (`-ENOKEY`) into success unless `CRYPTO_TFM_REQ_FORBID_WEAK_KEYS` is set; `des_algs[]` exports `"des"`/`"des3_ede"` with generic driver names and cipher callbacks.
- Dependencies/integration: thin wrappers over `<crypto/internal/des.h>` primitives `des_expand_key()`, `des_encrypt()`, `des3_ede_expand_key()`, etc.; registration is via `crypto_register_algs()`.
- Risks/study notes: on setkey failure the expanded context is zeroed, which is important because the raw crypto ops are otherwise trivial pass-throughs; no mode logic exists here, only 8-byte block transforms; useful as a base implementation consumed by templates like ECB/CBC/CTR.
