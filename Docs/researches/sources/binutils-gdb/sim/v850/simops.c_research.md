# Research: sources/binutils-gdb/sim/v850/simops.c

Source group: `group-000667-d6f0eeb90bf2`
Grouped report: `Docs/researches/groups/group-000667-d6f0eeb90bf2_research.md`

## `sources/binutils-gdb/sim/v850/simops.c`
- Purpose: main V850 simulator semantics file. It implements many `OP_*` instruction handlers, trace capture, trap/syscall emulation, integer/FPU helper routines, and MPU access checks.
- Important symbols: `type1_regs/type2_regs/type3_regs` encode register-list bit layouts for `prepare`/`push`/`pop`; `trace_input/trace_output/trace_result` serialize operand/result traces; `condition_met`, `Add32`, `Multiply64`, `divun`, `divn`, `v850_div*`, `v850_sh*`, `v850_sat*` are reusable arithmetic helpers.
- Dependencies: heavily relies on macros and globals from [`v850-sim.h`](sources/binutils-gdb/sim/v850/v850-sim.h), especially `State`, `PC`, `PSW`, `OP[]`, `load_mem`, `store_mem`; uses simulator core APIs like `sim_core_read_*`, `sim_engine_halt`, `sim_io_*`; trap 31 dispatches constants from `target-newlib-syscall.h`; also uses `libiberty` allocators/helpers.
- Integration role: this is the execution core behind the old semantic table style. Each `OP_*` returns instruction length in bytes, mutates architectural state directly, and depends on decode having already populated `OP[]`.
- Risks: file-local/global state assumes a single CPU in several places (`CPU` macro, trace globals, `simulator` global); many behaviors are macro-driven and implicit; trap/syscall support bridges simulated code to host I/O and host syscalls, so host ABI details leak in.
- Visible correctness hazards: `condition_met()` has no explicit `case 0x5`, so code `0x5` falls into `0x6`; `v850_sar/shl/shr()` compute carry with shifts that are unsafe when shift count is zero; `mpu_*_mem_test()` compares some ranges against `...L` twice instead of visible `...U`, which looks suspicious; `stat/fstat` marshalling is explicitly described as “wild-assed guesses”, so target layout compatibility is fragile.
- Study notes: the instruction handlers follow repeatable patterns: trace input, compute result/flags, write registers/memory, update `PSW`, trace output. The helper functions near the bottom are the cleaner entry points if you want architecture behavior without decode boilerplate.
