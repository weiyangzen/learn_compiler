# Research: sources/bpf-next/lib/raid6/Makefile

Source group: `group-003980-9c5de18ae23e`
Grouped report: `Docs/researches/groups/group-003980-9c5de18ae23e_research.md`

## `sources/bpf-next/lib/raid6/Makefile`
- Kbuild recipe for RAID6 PQ support, including core objects, arch-specific syndrome/recovery objects, generated sources, and the `mktables` host tool.
- Important build mechanics are `unroll.awk`-generated files (`int*.c`, `altivec*.c`, `vpermxor*.c`, `neon*.c`, `s390vx*.c`) and per-object flags such as Altivec and NEON FPU settings. Study note: this directory relies heavily on code generation at build time.
