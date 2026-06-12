# Research: sources/gcc/gcc/config/i386/dragonfly.h

## Purpose
Specializes the i386/DragonFly BSD target, mainly by aligning GCC's ABI-visible type model and assembly/debug conventions with DragonFly's ELF environment.

## Important APIs/Data Structures
- Assembly/comment macros `ASM_COMMENT_START`, `ASM_APP_ON`, `ASM_APP_OFF`
- ABI-facing types `SIZE_TYPE`, `PTRDIFF_TYPE`, `WCHAR_TYPE_SIZE`
- `DEBUGGER_REGNO`, `DEFAULT_PCC_STRUCT_RETURN`
- Stack-check and exec-stack hooks

## Control Flow
The file contains no functions; backend emission and ABI logic consume these macros during code generation and assembly output.

## Dependencies
Depends on generic i386 ELF machinery, debugger register maps, and DragonFly-specific dynamic-linker spec support.

## Integration Points
This header overlays generic x86 ELF behavior for DragonFly-specific ABI choices, including long-double rounding, profiling, and executable-stack marking.

## Risks
ABI macros like `DEFAULT_PCC_STRUCT_RETURN` and `TARGET_96_ROUND_53_LONG_DOUBLE` are semantically important and easy to regress. Because DragonFly dropped i386 long ago, 32-bit paths may receive less real-world exercise.

## Test/Build Signals
Target regression tests should verify type sizes, profiling symbol naming, executable-stack marking, and correct long-double/float model assumptions in 32-bit versus 64-bit modes.
