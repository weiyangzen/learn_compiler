# Research: sources/gcc/gcc/testsuite/gcc.target/nvptx/decl.c

## Purpose
This NVPTX testsuite file targets target backend code generation. The active entry points are `Foo`.

## Important APIs/Data Structures
Defined functions: `Foo`. File-scope state under observation: `extern const int cst_import`; `extern int glob_import`. Attributes explicitly exercised include `used`. Representative backend artifacts include `[r ][ ]*.visible .global [^,r ]*glob_export`, `[r ][ ]*.visible .global [^,r ]*cst_export`, `[r ][ ]*.global [^,r ]*glob_local`, `[r ][ ]*.global [^,r ]*cst_local`.

## Control Flow
`Foo` is a compact helper whose return expression is itself the code-generation pattern under test.

## Dependencies
Dependencies are minimal: the file mainly relies on the target backend, DejaGNU harness behavior, and compiler-provided builtins or predefined macros.

## Integration Points
The file plugs directly into the NVPTX backend path for target backend code generation. Success is judged through assembler-visible patterns such as `[r ][ ]*.visible .global [^,r ]*glob_export`, `[r ][ ]*.visible .global [^,r ]*cst_export`, `[r ][ ]*.global [^,r ]*glob_local` rather than through a complex user-facing API.

## Risks
Assembler regex checks can fail on harmless formatting or scheduling changes even when semantics remain correct.

## Test/Build Signals
Mode: { dg-do compile }. Final checks: `{ dg-final { scan-assembler "\[\r\n\]\[\t \]*.visible .global \[^,\r\n\]*glob_export" } }`, `{ dg-final { scan-assembler "\[\r\n\]\[\t \]*.visible .global \[^,\r\n\]*cst_export" } }`, `{ dg-final { scan-assembler "\[\r\n\]\[\t \]*.global \[^,\r\n\]*glob_local" } }`, `{ dg-final { scan-assembler "\[\r\n\]\[\t \]*.global \[^,\r\n\]*cst_local" } }`, `{ dg-final { scan-assembler "\[\r\n\]\[\t \]*.extern .global \[^,\r\n\]*glob_import" } }`, `{ dg-final { scan-assembler "\[\r\n\]\[\t \]*.extern .global \[^,\r\n\]*cst_import" } }`.
