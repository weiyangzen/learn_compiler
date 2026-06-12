# Research: sources/gcc/libgcc/config/ft32/prolog.S

## Purpose
This file provides reusable FT32 prologue helper entry points that spill a contiguous set of callee-saved registers before jumping into the function body.

## Important APIs/Data Structures
- Exports `__prolog_$r13` through `__prolog_$r28`.
- Each helper uses `exi $r13,$sp,0` followed by pushes of `r14` through the requested highest register.

## Control Flow
- Every helper captures the entry jump target in `r13`, pushes the required register set, and then jumps indirectly to the saved entry point.

## Dependencies
- Depends on the FT32 calling convention and compiler-generated references to these exact helper names.

## Integration Points
- Out-of-line shared prologue support for FT32-generated code.
- Complementary to the out-of-line epilogues in `ft32/epilog.S`.

## Risks
- Register-save coverage must exactly match compiler expectations or caller/callee state will be corrupted.

## Test/Build Signals
- Prologue-sharing codegen tests and stack/register preservation tests are the practical validation.
