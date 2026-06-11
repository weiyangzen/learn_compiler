# Research: sources/binutils-gdb/sim/common/sim-n-core.h

Source group: `group-000601-214b9dca69e1`
Grouped report: `Docs/researches/groups/group-000601-214b9dca69e1_research.md`

## `sources/binutils-gdb/sim/common/sim-n-core.h`
- Purpose: template generating aligned/unaligned/misaligned core memory accessors for a byte width `N` and carrier type width `M`.
- Important symbols: `sim_core_read_aligned_N`, `sim_core_read_unaligned_N`, `sim_core_read_misaligned_N`, corresponding write variants, `sim_core_trace_M`.
- Dependencies: requires `N`, optional `M`, core mapping/translation helpers, target/host endian helpers `T2H_M`/`H2T_M`/`SWAP_M`, alignment configuration macros, optional hardware-device hooks via `WITH_HW`.
- Integration role: this is the performance-critical memory access implementation behind instruction/data loads and stores, with tracing/profiling integrated inline.
- Risks: behavior varies sharply by `WITH_ALIGNMENT`, `WITH_XOR_ENDIAN`, and device mappings; mixed-alignment path aborts as “internal error”; template complexity can hide subtle byte-order issues.
- Study notes: essential file for understanding how simulator memory accesses reach RAM versus hardware devices and when alignment faults are synthesized.
