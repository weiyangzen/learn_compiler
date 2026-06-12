# Research: sources/gcc/gcc/testsuite/gcc.dg/torture/vshuf-main.inc

## Purpose
This file is a GCC testsuite macro-include fixture for `vshuf-main.inc` rather than a standalone test driver. Its purpose is to provide reusable declarations, macros, or helper bodies that companion tests include when constructing the actual testcase. Top-of-file notes describe intent such as Driver fragment for __builtin_shuffle of any vector shape.. It packages macro-driven vector shuffle cases so sibling runtime drivers can instantiate many lane permutations without duplicating the validation logic. The visible entrypoints or helper routines are abort, main.

## Important APIs/data structures
- Functions declared or defined in the file: abort, main.
- `extern` contracts relied on from the harness, libc, or companion translation units: abort.
- Macro fixtures or symbolic constants: T.
- File-scope objects or declaration anchors: d.
- GCC attributes that materially shape the testcase: noinline, noclone.
- GCC builtins referenced directly: __builtin_shuffle.
- Inline assembly is used to pin symbol names, preserve values, or force the compiler to materialize specific operand forms.

## Control flow
This helper file does not define an independent harness-visible execution path; its control flow is realized only when another testcase includes or expands it. Its callable helpers are abort, main. Macro expansion is driven by T.

## Dependencies
Builtin semantics matter for __builtin_shuffle. Attribute parsing and propagation matter via noinline, noclone. The file expects companion definitions from the harness, runtime, or libc for abort. Otherwise the file is self-contained and depends mainly on the standard `gcc.dg` harness plus the specific passes or diagnostics that its source pattern targets.

## Integration points
The include fragment integrates through macro expansion in a surrounding source file that supplies the concrete vector or testcase shape.

## Risks
Builtin folding or lowering is central, so front-end or middle-end refactors can change the exact form the test expects. Attribute semantics are part of the contract, making the testcase sensitive to parser or propagation changes. Inline assembly tightly couples the file to GCC symbol naming, operand classification, or register allocation behavior. As a shared fixture, even a small edit can cascade into failures across multiple sibling tests.

## Test/build signals
Build/test signal summary: 55 source lines, 967 bytes, builtin coverage, attribute coverage, shared fixture coverage.
