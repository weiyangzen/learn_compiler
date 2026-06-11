# Research: sources/bpf-next/lib/raid6/recov_neon_inner.c

Source group: `group-003980-9c5de18ae23e`
Grouped report: `Docs/researches/groups/group-003980-9c5de18ae23e_research.md`

## `sources/bpf-next/lib/raid6/recov_neon_inner.c`
- Explicit NEON-intrinsics implementation of the two RAID6 recovery kernels, using nibble extraction plus `vqtbl1q_u8` table lookups into `pbmul`/`qmul`.
- Includes an AArch32 compatibility implementation of `vqtbl1q_u8()` because only 64-bit `vtbl.8` exists there. Study note: this is a direct vectorized counterpart to the scalar loops in `recov.c`.
