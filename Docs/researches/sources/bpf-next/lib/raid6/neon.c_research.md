# Research: sources/bpf-next/lib/raid6/neon.c

Source group: `group-003980-9c5de18ae23e`
Grouped report: `Docs/researches/groups/group-003980-9c5de18ae23e_research.md`

## `sources/bpf-next/lib/raid6/neon.c`
- ARM/AArch64 NEON wrapper layer for generated RAID6 syndrome/xor-syndrome implementations in `neon{1,2,4,8}.c`.
- `RAID6_NEON_WRAPPER(n)` emits FPU-guarded `raid6_calls` objects and preserves the rule that all actual NEON instructions stay inside `scoped_ksimd()`. Study note: this mirrors the RAID5 XOR NEON design.
