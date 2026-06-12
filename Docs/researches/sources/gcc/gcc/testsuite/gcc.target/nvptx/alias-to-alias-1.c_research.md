# Research: sources/gcc/gcc/testsuite/gcc.target/nvptx/alias-to-alias-1.c

## Purpose
Alias to alias; 'libgomp.c-c++-common/pr96390.c'. The file is intentionally small and relies on testsuite directives as its primary observable contract.

## Important APIs/Data Structures
File-scope state under observation: `int v`. Builtin or runtime touchpoints: `__builtin_abort`. Attributes explicitly exercised include `alias ("foo"`, `alias ("bar"`.

## Control Flow
Executable control flow is absent or trivial; the harness primarily observes compilation artifacts instead of runtime behavior.

## Dependencies
Option-sensitive behavior is driven by `{ dg-options -save-temps }`, `{ dg-add-options nvptx_alias_ptx }`.

## Integration Points
The file plugs directly into the NVPTX backend path for symbol alias support.

## Risks
Assembler regex checks can fail on harmless formatting or scheduling changes even when semantics remain correct. The executable body is minimal, so most assurance comes from metadata and codegen checks rather than end-to-end behavior.

## Test/Build Signals
Mode: { dg-do link }; { dg-do run { target nvptx_runtime_alias_ptx } }. Options: { dg-options -save-temps }; { dg-add-options nvptx_alias_ptx }. Final checks: `{ dg-final { scan-assembler-times {(?n)^// BEGIN GLOBAL FUNCTION DECL: foo$} 1 } }`, `{ dg-final { scan-assembler-times {(?n)^\.visible \.func foo;$} 1 } }`, `{ dg-final { scan-assembler-times {(?n)^// BEGIN GLOBAL FUNCTION DEF: foo$} 1 } }`, `{ dg-final { scan-assembler-times {(?n)^\.visible \.func foo$} 1 } }`, `{ dg-final { scan-assembler-times {(?n)^// BEGIN GLOBAL FUNCTION DECL: bar$} 1 } }`, `{ dg-final { scan-assembler-times {(?n)^\.visible \.func bar;$} 1 } }`, `{ dg-final { scan-assembler-times {(?n)^// BEGIN GLOBAL FUNCTION DEF: bar$} 1 } }`, `{ dg-final { scan-assembler-times {(?n)^\.alias bar,foo;$} 1 } }`.
