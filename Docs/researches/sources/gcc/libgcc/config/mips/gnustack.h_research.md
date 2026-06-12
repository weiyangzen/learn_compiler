# Research: sources/gcc/libgcc/config/mips/gnustack.h

## Purpose
This header centralizes when the MIPS runtime should emit a `.note.GNU-stack` marker. It is a policy shim used by several assembly files to avoid requesting an executable stack when the target configuration does not need one.

## Important APIs/Data Structures
The only relevant interface is the conditional assembler fragment guarded by none and "config.h". When the conditions match, the header emits `.section .note.GNU-stack,"",%progbits` followed by `.previous`.

## Control Flow
There is no executable control flow. The preprocessor either emits or suppresses the note section based on ELF, Linux, libc stack policy, and soft-float settings.

## Dependencies
It depends on `config.h` and target macros such as `__ELF__`, `__linux__`, `TARGET_LIBC_GNUSTACK`, and `__mips_soft_float`.

## Integration Points
Assembly sources include this header to inherit a consistent stack-note policy instead of duplicating target checks in each file.

## Risks
The file is tiny, but incorrect conditions here would silently flip the stack-executable bit across multiple objects. That is both a security and compatibility concern.

## Test/Build Signals
Successful assembly or compilation into the MIPS libgcc objects is the first signal. Runtime coverage should exercise the corresponding ABI path, such as startup sequencing, soft-float emulation, unwind through a signal frame, or helper calls emitted by the compiler.
