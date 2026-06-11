# Research: sources/binutils-gdb/gdb/rx-tdep.c

Source group: `group-000351-2d743f49322b`
Grouped report: `Docs/researches/groups/group-000351-2d743f49322b_research.md`

## `sources/binutils-gdb/gdb/rx-tdep.c`
- Purpose: Renesas RX target-dependent GDB backend covering register layout, prologue analysis, frame unwinding, ABI argument/return handling, breakpoint encoding, DWARF register mapping, and gdbarch initialization.
- Important symbols/configuration:
  - RX register numbers/constants: `RX_SP_REGNUM`, `RX_FP_REGNUM`, `RX_PC_REGNUM`, etc.
  - `rx_gdbarch_tdep`: stores ELF multilib flags and PSW/FPSW type slots.
  - `rx_prologue`: analysis result with frame type, frame size, frame-pointer use, saved-register offsets, and `prologue_end`.
  - Prologue engine: `rx_analyze_prologue`, `check_for_saved`, `rx_get_opcode_byte`.
  - Frame handling: `rx_frame_type`, `rx_frame_base`, `rx_frame_prev_register`, sniffers/unwinders for normal vs exception frames.
  - Call ABI: `rx_push_dummy_call`, `rx_return_value`.
  - Architecture init: `rx_gdbarch_init`.
- Dependencies/integration:
  - Uses RX opcode decoder (`opcode/rx.h`, `rx_decode_opcode`) and `prologue-value` symbolic execution (`pv_t`, `pv_area`) to infer saves and stack layout.
  - Consumes ELF `e_flags` to pick double/long-double size.
  - Registers unwinders before/after DWARF unwinders to cover exception frames specially.
  - Uses generated target description `features/rx.c`.
- Risks:
  - Prologue analysis is pattern-based on a fixed set of instructions; unusual compiler output can stop analysis early or mis-size frames.
  - `rx_frame_type` scans until a return instruction and guesses frame class from `rts`/`rte`/`rtfi`; atypical control flow may confuse it.
  - Dummy-call ABI code contains many edge cases around varargs, struct returns, multi-register scalars, and alignment.
- Study notes:
  - The most important implementation idea is symbolic register/stack simulation rather than raw byte-pattern matching.
  - `rx_push_dummy_call` is the ABI reference point for inferior function calls under GDB.
