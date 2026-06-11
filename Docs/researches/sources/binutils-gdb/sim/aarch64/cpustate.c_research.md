# Research: sources/binutils-gdb/sim/aarch64/cpustate.c

Source group: `group-000593-3054b2c1a8f8`
Grouped report: `Docs/researches/groups/group-000593-3054b2c1a8f8_research.md`

## `sources/binutils-gdb/sim/aarch64/cpustate.c`
Purpose: implements AArch64 CPU state accessors and mutation logic for general registers, flags, PC flow, floating-point/vector registers, and a few system registers.

Important symbols/configuration:
- `reg_num(reg)` maps architectural `R31` either to actual `SP` or to synthetic zero register slot `32`, depending on `r31_is_sp`.
- GPR setters/getters: `aarch64_{get,set}_reg_{u64,s64,u32,s32,u16,s16,u8,s8}`.
- 32-bit GPR writes explicitly zero the upper 32 bits before storing, matching AArch64 W-register semantics.
- PC flow helpers: `aarch64_get_PC`, `aarch64_get_next_PC`, `aarch64_set_next_PC`, `aarch64_set_next_PC_by_offset`, `aarch64_update_PC`, `aarch64_save_LR`.
- CPSR handling is narrowed to `NZCV` via `CPSR_ALL_FLAGS`; `decode_cpsr` is only for trace formatting.
- FP/vector accessors cover scalar half/float/double, 128-bit raw register copies, and typed vector lane access via `GET_VEC_ELEMENT` / `SET_VEC_ELEMENT`.
- `aarch64_set_FPSR` masks to `FPSR_ALL_FPSRS`; `aarch64_set_FPCR` stores raw value without masking.

Dependencies:
- Uses `sim-main.h`, `sim-signal.h`, `simulator.h`, `libiberty.h`, and `aarch64-sim.h`.
- Uses simulator tracing and halting hooks: `TRACE_REGISTER`, `TRACE_REGISTER_P`, `sim_engine_halt`, `CPU_STATE`.
- Depends on type/enum definitions from `cpustate.h`.

Integration role:
- This is the architectural state API used by instruction execution, decode/execute helpers, memory/system emulation, and the GDB register bridge in `interp.c`.

Risks:
- `aarch64_get_FP_half` / `aarch64_set_FP_half` fake half precision by packing/unpacking through a `float` with one 16-bit half-word zeroed. This is a representation shortcut, not IEEE-754 half conversion.
- `aarch64_reg_set` in `interp.c` feeds FP registers through `aarch64_set_FP_double((double) val)`, so debugger register writes likely do numeric conversion rather than raw bit-preserving writes.
- Vector element bounds violations halt the simulator with `SIM_SIGBUS`; callers must validate lane counts precisely.
- `FPCR` is unmasked while `FPSR` is masked, so control-register validation is looser.

Study notes:
- Focus on the `R31`/`SP`/`ZR` split and the zeroing behavior on 32-bit writes; those are easy places for instruction emulation bugs.
- The trace messages reveal intended semantics and are useful for understanding control-flow updates.
