# Research: sources/bpf-next/lib/raid6/recov_neon.c

Source group: `group-003980-9c5de18ae23e`
Grouped report: `Docs/researches/groups/group-003980-9c5de18ae23e_research.md`

## `sources/bpf-next/lib/raid6/recov_neon.c`
- NEON recovery wrapper: computes delta syndromes with the selected generator, then calls NEON inner helpers for the actual GF table math.
- Exports `raid6_recov_neon` at high priority `10`, gated by `cpu_has_neon()`. Integration note: this backend delegates all vector math to `recov_neon_inner.c`, keeping state management and RAID6 orchestration here.
