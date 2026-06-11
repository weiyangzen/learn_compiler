# Research: sources/binutils-gdb/sim/rx/rx.c

Source group: `group-000642-84c5dd1d7721`
Grouped report: `Docs/researches/groups/group-000642-84c5dd1d7721_research.md`

## `sources/binutils-gdb/sim/rx/rx.c`
Purpose: main RX instruction decode/execute engine for the stand-alone simulator, including exceptions, cycle modeling, and optional profiling.

Important symbols/configuration:
- Optional profiling under `WITH_PROFILE`: opcode name tables, operand-type maps, per-op/per-pair counters, `pipeline_stats`.
- Optional timing under `CYCLE_ACCURATE`: cycle/stall tracking, register load latency (`RL`/`RLD`), branch alignment penalties.
- Decode cache/page state: `get_byte_base`, `decode_cache_base`, `get_byte_page`, `reset_decoder`, `maybe_get_mem_page`.
- Operand plumbing: `get_op`, `put_op`, macros `GD/GS/PD/...`.
- Control/exception path: `decode_jmp_buf`, `generate_exception`, `generate_access_exception`, `do_fp_exception`.
- Execution core: `decode_opcode` big switch over `RXO_*` IDs.

Dependencies:
- `opcode/rx.h` for decoded opcode structures and IDs.
- `cpu.h`, `mem.h`, `fpu.h`, `misc.h`, `err.h`, `syscalls.h`.
- `reg.c`-provided globals/helpers (`regs`, `get_reg`, `put_reg`, `set_flags`, `condition_true`, flag masks).

Integration role:
- This is the RX simulator’s core interpreter loop body.
- Couples decode cache + memory subsystem + register/flag model + syscall/exception behavior.
- Produces GDB-compatible stop codes via `RX_MAKE_*` macros and `longjmp`.

Risks:
- Heavy macro use hides side effects, especially `MATH_OP`, `FLOAT_OP`, `SHIFT_OP`, timing macros.
- Global state (`regs`, decode cache, timing globals) makes concurrent use unsafe.
- Some behavior intentionally reflects observed hardware over docs; comments note spec/chip mismatches.
- Special privilege and PSW update paths are scattered across opcode handlers and easy to regress.

Study notes:
- Start with `decode_opcode`, then trace helpers `get_op`/`put_op`.
- For timing questions, follow `CYCLE_ACCURATE` blocks and `regs.m2m`, `regs.rt`, `regs.fast_return`.
- Exception flow uses vector table reads from memory and falls back to host stop/exit behavior if vectors are uninstalled.
