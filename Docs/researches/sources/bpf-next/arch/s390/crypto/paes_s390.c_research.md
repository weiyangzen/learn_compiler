# Research: sources/bpf-next/arch/s390/crypto/paes_s390.c

Source group: `group-000863-f43c2e81d8e3`
Grouped report: `Docs/researches/groups/group-000863-f43c2e81d8e3_research.md`

## `sources/bpf-next/arch/s390/crypto/paes_s390.c`
- Purpose: protected-key AES driver for ECB/CBC/CTR/XTS, using the pkey subsystem to derive CPACF-digestible protected keys and a crypto engine to serialize retries when keys expire.
- Important symbols: context types `s390_paes_ctx`, `s390_pxts_ctx` with `pk_state`, `pk_lock`, `via_engine_ctr`, raw key blobs and converted `paes_protkey`; `convert_key()`, `paes_convert_key()`, `pxts_convert_key()` manage protected-key lifecycle; per-mode `*_do_crypt()` retry on CPACF returning short progress and can fall back to async engine rescheduling via `-ENOSPC`.
- Dependencies/integration: depends on CPACF protected-key function codes, `asm/pkey.h`, crypto engine framework, misc device backing for engine creation, and optional clear-key token wrapping controlled by module param `clrkey`.
- Risks/study notes: concurrency model intentionally tolerates races in key re-conversion because expired keys are detected by hardware and retried. Request-order preservation is handled by forcing subsequent requests through the engine once a tfm has queued work.
