# Research: sources/gcc/gcc/testsuite/gcc.target/nds32/builtin-mfsr-mtsr.c

## Purpose
Verify that we generate mfsr/mtsr instruction with builtin function. The active entry points are `test`.

## Important APIs/Data Structures
Defined functions: `test`. Builtin or runtime touchpoints: `__builtin_nds32_mfsr`, `__builtin_nds32_mtsr`. Representative backend artifacts include `mfsr`, `mtsr`.

## Control Flow
`test` calls NDS32 builtins directly so the backend must materialize the corresponding instructions.

## Dependencies
System/toolchain includes: `<nds32_intrinsic.h>`. Option-sensitive behavior is driven by `{ dg-options "-O0" }`.

## Integration Points
The file plugs directly into the NDS32 backend path for builtin instruction expansion. Success is judged through assembler-visible patterns such as `mfsr`, `mtsr` rather than through a complex user-facing API.

## Risks
Assembler regex checks can fail on harmless formatting or scheduling changes even when semantics remain correct.

## Test/Build Signals
Mode: { dg-do compile }. Options: { dg-options "-O0" }. Final checks: `{ dg-final { scan-assembler "\\tmfsr" } }`, `{ dg-final { scan-assembler "\\tmtsr" } }`.
