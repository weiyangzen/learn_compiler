# Research: sources/binutils-gdb/sim/common/sim-cpu.h

Source group: `group-000600-fbec077559ec`
Grouped report: `Docs/researches/groups/group-000600-fbec077559ec_research.md`

## `sources/binutils-gdb/sim/common/sim-cpu.h`
- Purpose: declares the common CPU pseudo-baseclass and CPU-facing callback interfaces.
- Important symbols: `struct _sim_cpu`, register access function types, PC fetch/store hooks, tracing/debug/profile fields, CGEN integration fields, and access macros like `CPU_PC_GET`.
- Dependencies/integration: intended for inclusion from `sim-base.h`; embeds `sim_cpu_core` from the memory subsystem and links CPU objects back to simulator state.
- Risks: CPU correctness depends on target code wiring function pointers (`reg_fetch`, `pc_fetch`, etc.) before the common helpers are used; debug/profile/model fields are present unconditionally but may be partially initialized.
- Study notes: the design separates framework-managed common fields from target-specific state in `CPU_ARCH_DATA`.
