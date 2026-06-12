# Research: sources/gcc/gcc/testsuite/gcc.target/msp430/size-optimized-shifts.c

## Purpose
Ensure that SImode shifts by a constant amount do not use the const_variant of the shift library code when optimizing for size. The active entry points are `foo`.

## Important APIs/Data Structures
Defined functions: `foo`. File-scope state under observation: `long a`; `long b`; `long c`; `long d`; `unsigned long e`; `unsigned long f`. Builtin or runtime touchpoints: `__mspabi_sral_4`, `__mspabi_srll_4`, `__mspabi_slll_4`, `__mspabi_sral`, `__mspabi_srll`, `__mspabi_slll`. Representative backend artifacts include `__mspabi_sral_4`, `__mspabi_srll_4`, `__mspabi_slll_4`, `__mspabi_sral`.

## Control Flow
`foo` follows a short straight-line path so the target-specific lowering stays easy to match with testsuite directives.

## Dependencies
Option-sensitive behavior is driven by `{ dg-options "-Os" }`. MSP ABI helper entry points are expected from libgcc/runtime support rather than this source file.

## Integration Points
The file plugs directly into the MSP430 backend path for MSP ABI helper selection. Success is judged through assembler-visible patterns such as `__mspabi_sral_4`, `__mspabi_srll_4`, `__mspabi_slll_4` rather than through a complex user-facing API.

## Risks
Assembler regex checks can fail on harmless formatting or scheduling changes even when semantics remain correct.

## Test/Build Signals
Mode: { dg-do compile }. Options: { dg-options "-Os" }. Final checks: `{ dg-final { scan-assembler-not "__mspabi_sral_4" } }`, `{ dg-final { scan-assembler-not "__mspabi_srll_4" } }`, `{ dg-final { scan-assembler-not "__mspabi_slll_4" } }`, `{ dg-final { scan-assembler "__mspabi_sral" } }`, `{ dg-final { scan-assembler "__mspabi_srll" } }`, `{ dg-final { scan-assembler "__mspabi_slll" } }`.
