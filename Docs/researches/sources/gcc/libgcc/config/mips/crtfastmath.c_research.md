# Research: sources/gcc/libgcc/config/mips/crtfastmath.c

## Purpose
This file installs a process-startup constructor that forces a fast-math-friendly MIPS FPU control word. Its job is to make hard-float programs begin with flush-to-zero enabled and round-to-nearest selected.

## Important APIs/Data Structures
The key entry point is the constructor `set_fast_math`. It uses `_FPU_SETCW` to write coprocessor 1 register `$31` and defines symbolic constants for flush-to-zero, rounding mode bits, and IEEE exception controls.

## Control Flow
When linked into a hard-float program, the constructor runs before `main`. It computes an FCSR value from `_FPU_FLUSH_TZ | _FPU_RC_NEAREST` and writes it directly to the hardware control register. There is no runtime branching beyond the outer `__mips_hard_float` guard.

## Dependencies
It depends on a hard-float MIPS environment and inline assembly support for `cfc1` and `ctc1`. No libc helpers are needed because it talks to the FPU control register directly.

## Integration Points
This is linked as a constructor-sidecar for binaries that want the target's fast-math startup behavior. The effect is global for the process because it changes the current thread's FPU control state before normal program code runs.

## Risks
Changing the initial FCSR is observable program behavior. Denormal flushing and suppressed IEEE exceptions can differ from stricter floating-point expectations, so this helper is only safe when the toolchain deliberately opts into the faster semantics.

## Test/Build Signals
Successful assembly or compilation into the MIPS libgcc objects is the first signal. Runtime coverage should exercise the corresponding ABI path, such as startup sequencing, soft-float emulation, unwind through a signal frame, or helper calls emitted by the compiler.
