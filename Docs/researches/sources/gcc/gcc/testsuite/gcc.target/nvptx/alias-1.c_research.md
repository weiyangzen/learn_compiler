# Research: sources/gcc/gcc/testsuite/gcc.target/nvptx/alias-1.c

## Purpose
This NVPTX testsuite file targets symbol alias support. The active entry points are `__f`.

## Important APIs/Data Structures
Defined functions: `__f`. File-scope state under observation: `int v`. Builtin or runtime touchpoints: `__builtin_abort`. Attributes explicitly exercised include `alias ("__f"`.

## Control Flow
`__f` follows a short straight-line path so the target-specific lowering stays easy to match with testsuite directives.

## Dependencies
Option-sensitive behavior is driven by `{ dg-options "-save-temps" }`, `{ dg-add-options nvptx_alias_ptx }`.

## Integration Points
The file plugs directly into the NVPTX backend path for symbol alias support.

## Risks
Assembler regex checks can fail on harmless formatting or scheduling changes even when semantics remain correct.

## Test/Build Signals
Mode: { dg-do link }; { dg-do run { target nvptx_runtime_alias_ptx } }. Options: { dg-options "-save-temps" }; { dg-add-options nvptx_alias_ptx }. Final checks: `{ dg-final { scan-assembler-times {(?n)^// BEGIN GLOBAL FUNCTION DECL: __f$} 1 } }`, `{ dg-final { scan-assembler-times {(?n)^\.visible \.func __f;$} 1 } }`, `{ dg-final { scan-assembler-times {(?n)^// BEGIN GLOBAL FUNCTION DEF: __f$} 1 } }`, `{ dg-final { scan-assembler-times {(?n)^\.visible \.func __f$} 1 } }`, `{ dg-final { scan-assembler-times {(?n)^// BEGIN GLOBAL FUNCTION DECL: f$} 1 } }`, `{ dg-final { scan-assembler-times {(?n)^\.visible \.func f;$} 1 } }`, `{ dg-final { scan-assembler-times {(?n)^// BEGIN GLOBAL FUNCTION DEF: f$} 1 } }`, `{ dg-final { scan-assembler-times {(?n)^\.alias f,__f;$} 1 } }`.
