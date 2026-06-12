# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/pcs/struct.h

## Purpose
This header is the local ABI harness for the `pcs/struct_*` tests. It pins all fixed-size SVE typedefs to the active `__ARM_FEATURE_SVE_BITS`, provides inline assembly helpers for `.variant_pcs` functions, and supplies the register-scrubbing macro used to expose calling-convention mistakes at runtime.

## Important APIs/Data Structures
Important items are `FIXED_ATTR`, `SVE_BYTES`, the `fixed_*` typedef family, `ASM_FUNCTION(NAME, RET_TYPE, ARG_TYPES, INSNS)` for defining external assembly stubs, and `CLEANSE` for clearing argument GPRs, vector registers, and predicate registers before each call.

## Control Flow
The header has no runtime control flow of its own. Its logic is compile-time configuration plus reusable inline asm fragments that the struct tests execute before and around ABI probes.

## Dependencies
Dependencies are `arm_sve.h`, the compiler-provided `__ARM_FEATURE_SVE_BITS` macro, GNU inline asm, and AArch64 support for `.variant_pcs`. Includes: arm_sve.h. Directives: No DejaGNU directives were present beyond default compilation.

## Integration Points
Every `struct_1_*`, `struct_2_*`, and `struct_3_*` source integrates through this header. It is the point where GCC front-end SVE type layout, hand-written assembler entry points, and runtime validation code agree on the same object representation.

## Risks
If the active SVE width macro and the compiler flag disagree, all downstream aggregate-layout assumptions collapse. The `CLEANSE` macro is also architecture-specific, so changing preserved register sets or clobbers could invalidate multiple tests at once.

## Test/Build Signals
Test and build signals are mostly indirect: a hard preprocessor error fires if fixed-width SVE support is missing, while includers use this header to drive `.variant_pcs` scans and `__builtin_abort` checks. File directives: No DejaGNU directives were present beyond default compilation.

