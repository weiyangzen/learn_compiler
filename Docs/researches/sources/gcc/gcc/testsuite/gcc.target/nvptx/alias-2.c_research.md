# Research: sources/gcc/gcc/testsuite/gcc.target/nvptx/alias-2.c

## Purpose
This NVPTX testsuite file targets symbol alias support. The file is intentionally small and relies on testsuite directives as its primary observable contract.

## Important APIs/Data Structures
There is no meaningful reusable API surface here beyond the translation-unit layout, target options, and testsuite directives.

## Control Flow
Executable control flow is absent or trivial; the harness primarily observes compilation artifacts instead of runtime behavior.

## Dependencies
Local includes: `alias-1.c` (also part of this assigned subset). Option-sensitive behavior is driven by `{ dg-options "-save-temps -O2" }`, `{ dg-add-options nvptx_alias_ptx }`.

## Integration Points
The file plugs directly into the NVPTX backend path for symbol alias support. It also follows the testsuite pattern of reusing helper translation units by textual inclusion while changing only local options or expected outputs.

## Risks
Assembler regex checks can fail on harmless formatting or scheduling changes even when semantics remain correct. The executable body is minimal, so most assurance comes from metadata and codegen checks rather than end-to-end behavior.

## Test/Build Signals
Mode: { dg-do link }; { dg-do run { target nvptx_runtime_alias_ptx } }. Options: { dg-options "-save-temps -O2" }; { dg-add-options nvptx_alias_ptx }. Final checks: `{ dg-final { scan-assembler-times {(?n)^// BEGIN GLOBAL FUNCTION DECL: __f$} 1 } }`, `{ dg-final { scan-assembler-times {(?n)^\.visible \.func __f;$} 1 } }`, `{ dg-final { scan-assembler-times {(?n)^// BEGIN GLOBAL FUNCTION DEF: __f$} 1 } }`, `{ dg-final { scan-assembler-times {(?n)^\.visible \.func __f$} 1 } }`, `{ dg-final { scan-assembler-times {(?n)^// BEGIN GLOBAL FUNCTION DECL: f$} 0 } }`, `{ dg-final { scan-assembler-times {(?n)^\.visible \.func f;$} 0 } }`, `{ dg-final { scan-assembler-times {(?n)^// BEGIN GLOBAL FUNCTION DEF: f$} 0 } }`, `{ dg-final { scan-assembler-times {(?n)^\.alias f,__f;$} 0 } }`.
