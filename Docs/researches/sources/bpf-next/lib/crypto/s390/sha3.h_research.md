# Research: sources/bpf-next/lib/crypto/s390/sha3.h

Source group: `group-003964-a6c612b79993`
Grouped report: `Docs/researches/groups/group-003964-a6c612b79993_research.md`

## `sources/bpf-next/lib/crypto/s390/sha3.h`
- Purpose: s390 SHA-3/SHAKE acceleration using CPACF `KIMD` and `KLMD`, with generic fallback and fast one-shot helpers.
- Important symbols/config: static keys `have_sha3` and `have_sha3_init_optim`; functions `sha3_absorb_blocks()`, `sha3_keccakf()`, `s390_sha3()`, `sha3_*_arch()`, `sha3_mod_init_arch()`.
- Dependencies/integration: used by generic `sha3.c`; relies on CPACF function availability, facility 86 for optimized initialization, and KMSAN unpoisoning.
- Risks: enablement is all-or-nothing across eight queried SHA-3 functions; mixed hardware support emits a warning; one-shot path depends on CPACF state initialization semantics.
- Study notes: `KIMD` is used for absorb/permutation, while `KLMD` supports whole-message hashing and optional “no initialization / data unit” optimization.
