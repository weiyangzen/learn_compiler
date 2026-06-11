# Research: sources/bpf-next/lib/crypto/arm64/sm3-neon-core.S

Source group: `group-003960-0321e2f1785a`
Grouped report: `Docs/researches/groups/group-003960-0321e2f1785a_research.md`

## `sources/bpf-next/lib/crypto/arm64/sm3-neon-core.S`
- Purpose: arm64 NEON-only SM3 implementation for CPUs with ASIMD but without SM3 instructions.
- Important symbols: large macro system around `R1`, `R2`, `LOAD_W_VEC_*`, and `SCHED_W_*`; exported `sm3_neon_transform`; `.LKtable` contains pre-rotated round constants.
- Dependencies/config: requires NEON; uses a substantial stack frame for expanded message words.
- Integration role: fallback accelerated SM3 backend under `sm3.h`.
- Risks: extremely macro-heavy and schedule-sensitive. The code interleaves round execution, message expansion, stack buffering, and next-block preload; this is powerful but hard to audit.
- Study notes: unlike the CE version, this file explicitly implements SM3 boolean functions `FF`/`GG`, `P0` behavior, and message expansion.
