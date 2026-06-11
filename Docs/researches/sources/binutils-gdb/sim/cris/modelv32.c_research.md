# Research: sources/binutils-gdb/sim/cris/modelv32.c

Source group: `group-000608-ee0c5cec72d3`
Grouped report: `Docs/researches/groups/group-000608-ee0c5cec72d3_research.md`

## `sources/binutils-gdb/sim/cris/modelv32.c`

- Purpose: machine-generated CRIS v32 simulator model file for GNU sim. It wires instruction descriptors to profiling/timing behavior and initializes the `crisv32` CPU model.
- Important symbols/configuration:
  - `#define WANT_CPU crisv32f` / `WANT_CPU_CRISV32F` select the CGEN-generated CPU variant before including `sim-main.h`.
  - Most `model_crisv32_*` functions compute per-instruction cycle cost under `#if WITH_PROFILE_MODEL_P`. They decode operands from `ARGBUF`, derive register/reference bitmasks, and dispatch to unit helpers such as `crisv32f_model_crisv32_u_exec`, `_u_mem`, `_u_mem_r`, `_u_mem_w`, `_u_const16`, `_u_const32`, `_u_branch`, `_u_jump`, `_u_multiply`, `_u_exec_to_sr`, `_u_movem_*`.
  - `crisv32_timing[]` is the central timing table: maps `CRISV32F_INSN_*` enums to model handlers plus functional-unit usage (`UNIT_CRISV32_U_*`).
  - `crisv32_model_init` allocates `MODEL_CRISV32_DATA`.
  - `crisv32_init_cpu` installs register/PC accessors, instruction metadata hooks, engine entry points, and `CPU_MAX_INSNS = CRISV32F_INSN__MAX`.
  - `crisv32f_prepare_run` lazily initializes the instruction descriptor table with `crisv32f_init_idesc_table`.
  - `crisv32_mach`, `crisv32_models[]`, and `crisv32f_imp_properties` register this implementation with the simulator core.
- Dependencies:
  - Heavy dependence on CGEN-generated simulator infrastructure: `SIM_CPU`, `ARGBUF`, `IDESC`, `CGEN_INSN`, `CPU_*` macros, engine functions, descriptor tables, register accessors, and unit-model helpers are all external.
  - Behavior is compile-time gated by `WITH_PROFILE_MODEL_P`, `WITH_SCACHE`, and `WITH_FAST`.
- Integration role: this is the glue between decoded CRIS v32 instructions and the simulator’s performance model. It does not implement ISA semantics directly; it annotates operand usage and unit consumption so profiling / cycle accounting can match the execution engine.
- Risks:
  - Because it is machine-generated, manual edits are likely to be lost and should be made in the generator/source descriptions instead.
  - Correctness depends on matching `abuf->fields.sfmt_*` layouts to each opcode; a generator/schema mismatch would silently mis-model operand dependencies.
  - `referenced` bit handling is subtle, especially for memory forms using `abuf->written`; mistakes would skew hazard/timing analysis without obvious functional failures.
  - The visible chunk shows a very repetitive table-driven style, which is good for consistency but hard to audit manually.
- Study notes:
  - Read this file as two layers: per-instruction wrappers first, then `crisv32_timing[]` as the authoritative registration table.
  - Memory forms typically follow a three-stage pattern: `_u_mem` -> `_u_mem_r` -> `_u_exec`; immediate/control-transfer forms prepend `_u_const16/_u_const32`, `_u_branch`, `_u_jump`, or `_u_skip4`.
  - For architecture bring-up, the highest-value cross-checks are the `CRISV32F_INSN_*` to handler mapping and the CPU init block at the end.
