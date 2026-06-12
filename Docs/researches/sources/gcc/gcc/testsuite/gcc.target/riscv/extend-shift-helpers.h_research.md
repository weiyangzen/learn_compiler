# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/extend-shift-helpers.h

## Purpose
Provides preprocessor macros that generate small helper functions for RISC-V extend/shift optimization tests, so multiple C test cases can share the same shape without duplicating handwritten helpers.

## Important APIs/Data Structures
- Macros and generated helpers: `EXTEND_SHIFT_HELPERS_H`, `RT_EXT_CT_RSHIFT_N_AT`, `SINT_EXT_SSHORT_RSHIFT_N_SINT`, `SINT_EXT_SSHORT_RSHIFT_N_SLONG`, `SLONG_EXT_SCHAR_RSHIFT_N_SLONG`, `SLONG_EXT_SINT_RSHIFT_N_SLONG`, `SLONG_EXT_SSHORT_RSHIFT_N_SINT`, `SLONG_EXT_SSHORT_RSHIFT_N_SLONG`, `UINT_EXT_USHORT_RSHIFT_N_UINT`, `UINT_EXT_USHORT_RSHIFT_N_ULONG`, and 3 more. These shape the repeated test patterns and reduce handwritten duplication.
- Notable types/data shapes: `long`, `char`, `short`, `int`. These types determine ABI width, sign-extension behavior, or floating-point mode in the generated code.

## Control Flow
The file has no standalone executable control flow. Its logic is encoded in preprocessor macros that stamp out helper functions in including tests.

## Dependencies
- The main dependency is the GCC DejaGnu testsuite harness plus the selected RISC-V backend configuration expressed through the file directives.

## Integration Points
The file integrates with the GCC DejaGnu testsuite rather than application code: its C bodies are compiled, preprocessed, or run under the directive set embedded in the source.

## Risks
- This test is sensitive to backend pattern changes: a legitimate instruction-selection refactor can break the expected scan strings even when semantics stay correct.

## Test/Build Signals
- The file relies on default DejaGnu compile behavior with no extra target directives beyond the source body itself.
