# Research: sources/gcc/libgcc/config/loongarch/crtfastmath.c

## Purpose
This file installs LoongArch hard-float 'fast math' process startup state by writing the floating-point control register from a constructor.

## Important APIs/Data Structures
- The main routine is the constructor `set_fast_math(void)` compiled only under `__loongarch_hard_float`.
- Macros `_FPU_GETCW` and `_FPU_SETCW` wrap raw `movfcsr2gr` and `movgr2fcsr` instructions.
- The file defines round-mode constants such as `_FPU_RC_NEAREST` and exception-mask constants such as `_FPU_IEEE` for readability.

## Control Flow
- At load time, the constructor computes an `fcr` value that selects round-to-nearest and leaves IEEE exceptions disabled.
- It then writes that value into FCSR register 0 before normal program code starts running.

## Dependencies
- The file depends on LoongArch hard-float support and assembler acceptance of the FCSR move instructions.
- It intentionally avoids libc calls and uses only the constructor mechanism plus inline assembly.

## Integration Points
- This object is the startup companion used when `-ffast-math`-style behavior wants a known floating-point control state before user code runs.
- It integrates with the C runtime through the constructor attribute rather than through explicit program-side calls.

## Risks
- The constructor overwrites process floating-point control state globally, so it can conflict with code expecting a different default environment early in startup.
- The file defines `_FPU_IEEE` but does not use it, which can mislead readers into assuming exception-enable handling is richer than it actually is.

## Test/Build Signals
- The signal is successful startup of hard-float LoongArch binaries linked with this object and correct observation of round-to-nearest behavior.
- Regression testing should include code that inspects FCSR near startup, because late failures may otherwise look like generic math drift rather than constructor-state issues.
