# Research: sources/binutils-gdb/sim/or1k/model.c

Source group: `group-000634-4e6a7cffcf5f`
Grouped report: `Docs/researches/groups/group-000634-4e6a7cffcf5f_research.md`

## `sources/binutils-gdb/sim/or1k/model.c`

Purpose: machine-generated CGEN model glue for the OpenRISC `or1k32bf` simulator. It wires instruction IDs to per-insn profiling/model handlers, model timing tables, CPU/model initialization, and `SIM_MACH` descriptors for two machine variants: `or32`/`or1200` and `or32nd`/`or1200nd`.

Important symbols/configuration:
- `#if WITH_PROFILE_MODEL_P` gates almost all timing/model code.
- Hundreds of `model_or1200_*` and `model_or1200nd_*` handlers all follow the same pattern: unpack `ARGBUF`, read `IDESC`, call `or1k32bf_model_or1200_u_exec` or `or1k32bf_model_or1200nd_u_exec`, and return accumulated cycles.
- `or1200_timing[]` and `or1200nd_timing[]` map `OR1K32BF_INSN_*` enum values to handlers and a single execution unit entry (`UNIT_OR1200_U_EXEC` / `UNIT_OR1200ND_U_EXEC`) with uniform `1,1` timing data.
- `or1200_model_init` / `or1200nd_model_init` allocate per-model data with `zalloc`.
- `or32_models[]`, `or32nd_models[]`, `or32_mach`, `or32nd_mach` register the machine/model names, CPU init hooks, and timing tables.
- `WITH_FAST` selects `or1k32bf_engine_run_fast` vs `or1k32bf_engine_run_full`; `WITH_SCACHE` affects implementation property sizing.

Dependencies/integration role:
- Depends on `sim-main.h` for simulator types/macros and on externally defined execution/model helpers such as `or1k32bf_model_or1200_u_exec`, `or1k32bf_init_idesc_table`, register/PC accessors, and engine entry points.
- `or1k32bf_prepare_run` lazily initializes the instruction descriptor table before execution.
- This file is the registration layer that makes the generated ISA description usable by the generic simulator framework.

Risks:
- It is explicitly machine-generated; manual edits are likely to be overwritten.
- Nearly all handlers are boilerplate wrappers, so behavior differences live elsewhere; debugging timing issues here usually means tracing the called `*_u_exec` helpers.
- Timing tables shown are flat and uniform; if realistic pipeline timing is expected, the current tables do not express it.
- Any mismatch between `OR1K32BF_INSN_*` enums, `ARGBUF` field formats, and timing table order would be hard to spot because of the volume of repeated code.

Study notes:
- Focus on the bottom-half integration points: `SIM_MODEL`, `SIM_MACH`, `prepare_run`, and the `*_timing[]` tables.
- For behavior, the real work is not in the wrapper functions; it is in the referenced `or1k32bf_model_or1200*_u_exec` implementations and generated instruction descriptor data.
