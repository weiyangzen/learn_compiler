# Research: sources/gcc/libgcc/config/sh/crt1.S

## Purpose
Implements the primary SuperH startup sequence. It clears `.bss`, optionally sets up VBR state and FPSCR, registers termination hooks, initializes profiling, and transfers control into init/main/exit.

## Important APIs/Data Structures
- Assembly labels/entrypoints: __ST_VBR, __timer_stack, old_vbr, profiling_enabled, start, start_l, set_sr, stop_profiling, mcleanup_k, monstartup_k, profiling_enabled_k2, start_k, etext_k, set_fpscr_k, stack_k, edata_k, and 51 more.
- Key macros/constants: VBR_SETUP.
- Included headers: "crt.h".

## Control Flow
1. Set up the initial stack and optionally repair/save/install the VBR when the target uses interrupt vectors.
2. Zero `.bss`, initialize FPSCR if an FPU exists, and choose an initial SR value depending on whether an RTOS timer hook is present.
3. Register `_fini` (and profiling cleanup when enabled), optionally start profiling, call `_init`, invoke `___setup_argv_and_call_main`, then tail into `_exit` with `main`'s result.

## Dependencies
- Direct headers: "crt.h".

## Integration Points
- Assembled into libgcc or CRT objects where the linker concatenates its section fragments with neighboring objects.
- Publishes labels/symbols such as __ST_VBR, __timer_stack, old_vbr, profiling_enabled, start, start_l, set_sr, stop_profiling, and 59 more that other startup code, linker scripts, or unwinders rely on.

## Risks
- Assembly is tightly coupled to ABI, relocation, and calling-convention details; small target changes can silently break runtime behavior.

## Test/Build Signals
- Build signal: this file is compiled only for its target/configuration slice, so successful assembly/compilation is an immediate target-support indicator.
- Test signal: startup/shutdown regressions show up as process initialization failures, constructor/destructor ordering bugs, or profiling hook misbehavior.
