# Research: sources/binutils-gdb/gdb/lm32-tdep.c

Source group: `group-000325-e4fda0afd030`
Grouped report: `Docs/researches/groups/group-000325-e4fda0afd030_research.md`

## `sources/binutils-gdb/gdb/lm32-tdep.c`
- Purpose: target-dependent GDB support for the Lattice Mico32 architecture, including register definitions, prologue analysis, frame unwinding, calling convention support, and breakpoint encoding.
- Important symbols/config:
  - Instruction decode helpers: `LM32_OPCODE`, `LM32_REG0/1/2`, `LM32_IMM16`.
  - Register metadata: `lm32_register_name`, `lm32_register_type`, `lm32_cannot_store_register`, `lm32_register_reggroup_p`.
  - Prologue/frame logic: `lm32_analyze_prologue`, `lm32_skip_prologue`, `lm32_frame_cache`, `lm32_frame_unwind`, `lm32_frame_base`.
  - Inferior call ABI: `lm32_push_dummy_call`, `lm32_return_value`, `lm32_extract_return_value`, `lm32_store_return_value`.
  - Breakpoints: `lm32_break_insn`, `lm32_breakpoint`.
  - Arch registration: `lm32_gdbarch_init`, `INIT_GDB_FILE (lm32_tdep)`.
- Dependencies/integration:
  - Uses simulator register numbers from `sim/sim-lm32.h` and opcode definitions from CGEN-generated `opcodes/lm32-desc.h`.
  - Hooks into GDB’s frame, unwinder, inferior-call, and breakpoint subsystems through `set_gdbarch_*`.
- Risks:
  - Prologue analysis is heuristic and instruction-pattern based; atypical compiler output can break unwinding or prologue skipping.
  - Return-value handling is deliberately limited: aggregates are largely treated as memory returns; comments note missing structure handling detail.
  - `lm32_frame_cache` derives saved register addresses from SP-relative stores and assumes conventional frame setup.
- Study notes:
  - The essential architecture model is simple 32-bit integer registers plus a small set of system registers.
  - For debugging correctness, the most important code paths are prologue analysis/unwinding and dummy-call argument marshalling.
