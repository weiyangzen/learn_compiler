# Research: sources/bpf-next/arch/m68k/fpsp040/x_store.S

Source group: `group-000756-3aebb99b2787`
Grouped report: `Docs/researches/groups/group-000756-3aebb99b2787_research.md`

## `sources/bpf-next/arch/m68k/fpsp040/x_store.S`
Shared store backend for exception handlers, routing internal extended results either to FPU registers or to memory in extended/single/double external formats. It depends on `mem_write`, `get_fline`, `g_opcls`, `g_dfmtou`, and `reg_dest`; the critical study area is the ad hoc precision conversion in `dest_sgl`/`dest_dbl`, which repacks sign/exponent/mantissa without an explicit rounding pass and therefore assumes prior exception-path rounding work.
