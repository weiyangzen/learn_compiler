# Research: sources/bpf-next/lib/raid6/neon.h

Source group: `group-003980-9c5de18ae23e`
Grouped report: `Docs/researches/groups/group-003980-9c5de18ae23e_research.md`

## `sources/bpf-next/lib/raid6/neon.h`
- Header declaring generated NEON syndrome functions plus the NEON inner recovery helpers used by `recov_neon.c`.
- Its ABI is split between high-level syndrome generators (`raid6_neonN_*_real`) and byte-vector recovery primitives (`__raid6_*_recov_neon`).
