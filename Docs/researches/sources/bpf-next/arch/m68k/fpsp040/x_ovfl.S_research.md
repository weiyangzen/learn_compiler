# Research: sources/bpf-next/arch/m68k/fpsp040/x_ovfl.S

Source group: `group-000756-3aebb99b2787`
Grouped report: `Docs/researches/groups/group-000756-3aebb99b2787_research.md`

## `sources/bpf-next/arch/m68k/fpsp040/x_ovfl.S`
`fpsp_ovfl` saves state, forces the accumulated inexact bit the 68040 forgets, computes a compatibility overflow result through `ovf_adj`, stores it, and then routes either to `real_ovfl`, `real_inex`, or normal completion. It depends on `ovf_r_x2`, `ovf_r_x3`, `store`, `g_opcls`, `b1238_fix`, and saved E1/E3 frame metadata; study the E3 dirty-bit clearing and the separation between opclass-3 memory stores versus other destinations, since that controls both architectural state and follow-on exception delivery.
