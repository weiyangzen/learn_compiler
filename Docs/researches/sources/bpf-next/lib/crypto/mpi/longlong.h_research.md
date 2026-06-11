# Research: sources/bpf-next/lib/crypto/mpi/longlong.h

Source group: `group-003962-79330a8b2b0f`
Grouped report: `Docs/researches/groups/group-003962-79330a8b2b0f_research.md`

## `sources/bpf-next/lib/crypto/mpi/longlong.h`
Purpose: architecture-tuned low-level multiword arithmetic primitives for the MPI code, especially `umul_ppmm`, `udiv_qrnnd`, `add_ssaaaa`, `sub_ddmmss`, and zero-count helpers. Important symbols/config: callers must predefine `UWtype`, `UHWtype`, `UDWtype`, `W_TYPE_SIZE`, plus 32/64-bit signed/unsigned helper types; generic fallbacks derive from `__ll_lowpart`, `__ll_highpart`, and `__udiv_qrnnd_c`. Dependencies/integration: included by MPI division, bit, and power code; uses `<linux/count_zeros.h>` and many arch/compiler conditionals to select inline asm or C. Risks/study notes: this is portability-critical and full of legacy per-CPU paths, normalization assumptions, and performance constants (`UMUL_TIME`, `UDIV_TIME`); review the generic fallback path first, then any target architecture block actually relevant to the build.
