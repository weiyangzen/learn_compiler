# Research: sources/bpf-next/arch/s390/crypto/aes_s390.c

Source group: `group-000863-f43c2e81d8e3`
Grouped report: `Docs/researches/groups/group-000863-f43c2e81d8e3_research.md`

## `sources/bpf-next/arch/s390/crypto/aes_s390.c`
- Purpose: hardware-accelerated AES implementation for s390, registering `ecb(aes)`, `cbc(aes)`, `ctr(aes)`, `xts(aes)` and `gcm(aes)` using CPACF with software fallbacks where needed.
- Important symbols: context types `s390_aes_ctx`, `s390_xts_ctx`; per-mode `*_set_key` choose CPACF function codes and store raw keys; fallback plumbing allocates same-name software skciphers; CTR uses shared page `ctrblk` under `ctrblk_lock`; GCM implements its own scatterlist walkers (`gcm_sg_walk`) around `cpacf_kma()`.
- Dependencies/integration: relies on Linux crypto API registration, CPACF function probing/query masks, skcipher walk helpers, scatterwalk, and module CPU feature matching on `S390_CPU_FEATURE_MSA`.
- Risks/study notes: mode availability is runtime-probed per function code, so some algorithms may register while others do not. GCM code is intricate because it streams AAD/plaintext across potentially fragmented SGs; correctness depends on walk buffering and tag handling.
