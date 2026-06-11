# Research: sources/binutils-gdb/gdb/ravenscar-thread.h

Source group: `group-000345-355d4bc9280d`
Grouped report: `Docs/researches/groups/group-000345-355d4bc9280d_research.md`

## `sources/binutils-gdb/gdb/ravenscar-thread.h`
- Purpose: architecture-specific policy object for Ravenscar saved-register layout and lazy-FPU rules.
- Important symbols/config: `ravenscar_arch_ops` constructor parameters define register-offset table, stack-saved register range, lazy-FPU metadata (`v_init_offset`, `fpu_context_offset`, FP register range).
- Key behavior: `on_demand_fp()` and `is_fp_register()` classify special FP handling; `fetch_register`/`store_register` move registers between task context memory and a `regcache`; helpers decide whether a register comes from the thread descriptor or from stack save area.
- Dependencies/integration: consumed by `gdbarch_ravenscar_ops(...)` users in `ravenscar-thread.c`; relies on `gdb::array_view`, `regcache`, `CORE_ADDR`, and GDB register numbering.
- Risks: correctness is entirely offset-driven; bad architecture tables silently corrupt register views. Constructor asserts catch some shape errors, not semantic offset mistakes.
- Study notes: this is a compact ABI contract between per-architecture Ravenscar support and the generic task-thread layer.
