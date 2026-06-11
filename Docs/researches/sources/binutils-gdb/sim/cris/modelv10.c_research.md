# Research: sources/binutils-gdb/sim/cris/modelv10.c

Source group: `group-000607-d1dcd906382f`
Grouped report: `Docs/researches/groups/group-000607-d1dcd906382f_research.md`

## `sources/binutils-gdb/sim/cris/modelv10.c`

Machine-generated CGEN support for the `crisv10f` simulator model. Its main job is to describe per-instruction profiling/timing behavior and wire the CRIS v10 CPU into the GNU simulator runtime. Most of the file exists only when `WITH_PROFILE_MODEL_P` is enabled; without profiling, only model registration and CPU setup remain.

Important symbols and configuration:
- `WANT_CPU crisv10f` / `WANT_CPU_CRISV10F` select the target CPU variant before including `sim-main.h`.
- Hundreds of `model_crisv10_*` static handlers compute cycle counts by dispatching to unit helpers such as `crisv10f_model_crisv10_u_exec`, `_u_mem`, `_u_const16`, `_u_const32`, `_u_multiply`, `_u_movem`, and `_u_stall`.
- Each handler reads decoded operands from `ARGBUF` via `SEM_ARGBUF` and a local `FLD(...)` macro; most handlers ignore operands except special cases like `movem`, which passes `in_Rd` and a `referenced` bitmask into `_u_movem`.
- `crisv10_timing[]` is the central timing table mapping `CRISV10F_INSN_*` enum values to a handler plus a declarative unit schedule (`UNIT_CRISV10_*`).
- `crisv10_model_init` allocates `MODEL_CRISV10_DATA` into `CPU_MODEL_DATA(cpu)`.
- `crisv10_init_cpu` installs register/PC accessors, instruction metadata access, engine entry points, and instruction-count limits.
- `crisv10_mach` is the exported machine descriptor tying together model list, implementation properties, CPU init, and prepare-run hook.

Dependencies and integration role:
- Depends on simulator core types/macros from `sim-main.h` and on CRIS v10 generated/runtime helpers such as `crisv10f_init_idesc_table`, `crisv10f_fetch_register`, `crisv10f_engine_run_full`, and `CPU_IDESC`.
- Integrates at two levels: profiling/timing (`SIM_MODEL`, `INSN_TIMING`) and CPU execution plumbing (`SIM_MACH`, engine callbacks, register/PC hooks).
- `crisv10f_prepare_run` lazily initializes the instruction descriptor table before execution, and `crisv10f_get_idata` exposes decoded instruction metadata back to the framework.

Risks and caveats:
- The file is generated, so manual edits are fragile and likely overwritten.
- Correctness depends heavily on synchronization between `CRISV10F_INSN_*` enum ordering, handler functions, and `crisv10_timing[]`; a mismatch would silently skew profiling or dispatch metadata.
- The repeated boilerplate means bugs in generation templates could affect many instructions uniformly.
- Comments note an assumption that `UNIT_NONE == 0`; table consumers rely on that implicit convention.

Study notes:
- The useful structure is not individual handlers but the pattern classes: pure execute, const+execute, mem+execute, multiply+execute, movem+execute, and stall-bearing sequences like `addcpc` / `addspcpc`.
- For understanding CRIS simulator timing, start with `crisv10_timing[]`; the handlers mostly just translate decoded operands into calls on modeling units.
- The file separates architectural execution from performance modeling: instruction semantics live elsewhere, while this file models resource usage and registers the CPU/machine shape.
