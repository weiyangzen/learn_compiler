# Research: sources/bpf-next/arch/s390/crypto/phmac_s390.c

Source group: `group-000863-f43c2e81d8e3`
Grouped report: `Docs/researches/groups/group-000863-f43c2e81d8e3_research.md`

## `sources/bpf-next/arch/s390/crypto/phmac_s390.c`
- Purpose: protected-key asynchronous HMAC-SHA224/256/384/512 using CPACF PHMAC and pkey-derived protected HMAC keys.
- Important symbols: `phmac_tfm_ctx` mirrors PAES protected-key state; `kmac_sha2_ctx` stores parameter block, GR0 state, buffer, and lengths; `hash_walk_helper` wraps `crypto_hash_walk`; `phmac_kmac_update/final` handle synchronous or engine-driven retries; `phmac_setkey()` embeds raw selftest keys into pkey clear-key token format when `!tested`; macro `S390_ASYNC_PHMAC_ALG` defines four ahash engine algs.
- Dependencies/integration: uses crypto engine, CPACF KMAC/PHMAC/KLMD, pkey conversion, misc device-backed engine, and ahash state import/export.
- Risks/study notes: request context is stateful across async retries; `async_op` determines whether queued work resumes update, final, or finup. Like PAES, protected-key expiry is surfaced as `-EKEYEXPIRED` and converted into engine rescheduling.
