# Research: sources/gcc/gcc/config/i386/cetintrin.h

## Purpose
Exposes user-mode Control-flow Enforcement Technology shadow-stack intrinsics, primarily for reading and updating the shadow stack pointer and related state.

## Important APIs/Data Structures
- `_get_ssp`, `_inc_ssp`
- `_saveprevssp`, `_rstorssp`
- `_wrssd`, `_wrssq`, `_wrussd`, `_wrussq`
- `_setssbsy`, `_clrssbsy`
- Width split between 32-bit and 64-bit targets

## Control Flow
The header requires inclusion via `<x86gprintrin.h>`, conditionally enables `shstk`, and then provides inline wrappers around CET builtins. `_get_ssp` and some write intrinsics are specialized by target width; the rest are shared.

## Dependencies
Depends on x86 GPR intrinsic umbrella headers and backend builtins for shadow-stack operations.

## Integration Points
This is the C intrinsic companion to the assembler-side CET support in `cet.h`. It gives user code direct access to CET state-manipulation instructions without inline assembly.

## Risks
These intrinsics manipulate security-sensitive execution state. Incorrect use can break shadow-stack invariants or fault at runtime. The header also assumes architectural and OS support; it does not validate runtime enablement.

## Test/Build Signals
Compile tests should cover 32-bit and 64-bit forms separately. Assembly checks should confirm CET instructions are emitted only when `-mshstk` or equivalent target attributes are active.
