# Research: sources/binutils-gdb/sim/m32r/modelx.c

Source group: `group-000624-985f2fa1c384`
Grouped report: `Docs/researches/groups/group-000624-985f2fa1c384_research.md`

## `sources/binutils-gdb/sim/m32r/modelx.c`
- Purpose: machine-generated profiling/model layer for the `m32rxf` simulator variant. Each `model_m32rx_*` function converts decoded operand metadata from `ARGBUF` into calls to per-unit timing helpers such as `m32rxf_model_m32rx_u_exec`, `_u_cti`, `_u_cmp`, `_u_load`, `_u_store`, and `_u_mac`, returning cycle counts.
- Important symbols/config: `WANT_CPU m32rxf`, `WITH_PROFILE_MODEL_P`, `WITH_SCACHE`, `WITH_FAST`; `m32rx_timing[]` maps `M32RXF_INSN_*` opcodes to model callbacks plus unit/latency tuples; `m32rx_models[]`, `m32rxf_imp_properties`, `m32rx_init_cpu`, and `m32rx_mach` register the machine with the sim core.
- Dependencies: `sim-main.h` for simulator types/macros; `ARGBUF`/`IDESC`/`CPU_IDESC`; external register/PC handlers (`m32rxf_fetch_register`, `m32rxf_store_register`, `m32rxf_h_pc_get`, `m32rxf_h_pc_set`); engine entry points (`m32rxf_engine_run_full`/`_fast`); IDESC bootstrap (`m32rxf_init_idesc_table`).
- Integration role: this file is the bridge between decoded instruction semantics and the simulator’s performance model. The `abuf->written` bitmask is reused to decide whether modeled resources were actually written on conditional instructions, so timing depends on semantic-side bookkeeping, not only opcode identity.
- Risks: manual edits are fragile because the file is CGEN-generated; the code is heavily pattern-based and easy to misread. Audit-worthy spots are compound ops that model two units (`beq`, `ld_plus`, `st_plus` family), long-latency entries (`div`/`rem` at 37 cycles, `divh` at 21), and handlers that derive resource references from `abuf->written` rather than direct operands.
- Study notes: `m32rxf` here is not the same CPU flavor as the `m32rbf` semantics files below. For understanding behavior, read this beside semantic writers of `abuf->written` and branch side effects, especially for conditional branches, `div*`/`rem*`, `lock`/`unlock`, and post-increment/decrement memory ops.
