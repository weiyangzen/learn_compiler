# Research: sources/gcc/gcc/config/arm/semi.h

## Purpose
This header defines defaults for ARM semihosted platforms. It sets basic startup files, library choices, assembler flags, and default ABI/float policy for a minimal semihosted environment.

## Important APIs/data structures
- `STARTFILE_SPEC`, `LIB_SPEC`, `SUBTARGET_CPP_SPEC`, `LINK_SPEC`
- `TARGET_DEFAULT_FLOAT_ABI`, `TARGET_DEFAULT`
- `SUBTARGET_EXTRA_SPECS`, `SUBTARGET_EXTRA_ASM_SPEC`, `ASM_SPEC`

## Control flow
- Provides fallback definitions only when a value is not already supplied.
- `ASM_SPEC` forwards PIC requests to the assembler with `-k`, along with endian, CPU, float, FPU, and Thumb-interwork options.
- The long comment makes the intent explicit: if PIC is requested and binutils do not support it, the assembler should fail rather than silently accept an unsupported mode.

## Dependencies
- Depends on generic ARM spec variables such as `arm_cpu_spec`, `FPIE_OR_FPIC_SPEC`, and float/FPU option handling.
- Assumes semihosted runtime pieces like `crt0.o` and `-lc` exist in the target environment.

## Integration points
- Driver spec generation for semihosted ARM toolchains.
- Assembly command-line synthesis for PIC-sensitive semihosted builds.

## Risks
- The deliberate pass-through of `-k` means compatibility depends on the assembler correctly rejecting unsupported PIC options.
- Because most definitions are guarded with `#ifndef`, include order can silently change effective behavior.

## Test/build signals
- Specs tests should verify `crt0.o`, `-lc`, and `-D__semi__`.
- PIC option tests should confirm the assembler receives `-k`.
