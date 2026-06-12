# Research: sources/gcc/gcc/testsuite/gcc.target/sparc/overflow-6.c

## Purpose
This SPARC overflow test checks how GCC lowers `__builtin_*_overflow` operations to condition-code-producing arithmetic and overflow-detect branches or carry chains.

## Important APIs/Data Structures
Functions under test: `add`, `main`. Compiler builtins: `__builtin_abort`, `__builtin_add_overflow`. Target intrinsics/macros: `_builtin_abort()`, `_builtin_add_overflow()`. Headers or helper sources: `limits.h`.

## Control Flow
Each helper wraps one overflow builtin and returns the builtin boolean flag after storing the arithmetic result through an out-parameter. In the runtime regression variant, `main()` invokes the helper on an overflowing case and aborts if GCC fails to report overflow.

## Dependencies
Source-level dependencies: `limits.h`.

## Integration Points
Harness mode: `run `. Integration point: the file participates directly in the GCC target testsuite, where DejaGnu compiles or runs it and interprets the final scan directives against generated artifacts.

## Risks
The test is strongly tied to exact instruction selection, so benign backend refactors or alternate but correct code sequences may require updating scan patterns.

## Test/Build Signals
No explicit final scan directives are present; behavior is validated by compilation or runtime execution.
