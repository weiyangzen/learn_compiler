# Research: sources/gcc/libgcc/config/i386/value-unwind.h

## Purpose
Adds a target-property macro telling the unwinder that register values are stored directly as `_Unwind_Word` values inside the unwind context on x32.

## Important APIs/Data Structures
The only API surface is the conditional definition of `REG_VALUE_IN_UNWIND_CONTEXT` when compiling for `__x86_64` without `__LP64__`, which matches the x32 ABI.

## Control Flow
There is no runtime flow. Preprocessor evaluation decides whether downstream unwind code compiles direct value access instead of pointer-based register-location access.

## Dependencies
Depends only on compiler predefined macros for the active ABI and on surrounding unwind sources that test `REG_VALUE_IN_UNWIND_CONTEXT`.

## Integration Points
Integrated into the x86 unwinder configuration path to reconcile x32 register representation with generic DWARF2 unwind code.

## Risks
The risk is ABI drift: if x32 stops matching this representation assumption, unwind register recovery will be wrong wherever the macro is consumed.

## Test/Build Signals
The main build signal is that the macro becomes active only on x32 builds. Runtime confirmation comes indirectly from successful exception handling and backtraces on x32 binaries.
