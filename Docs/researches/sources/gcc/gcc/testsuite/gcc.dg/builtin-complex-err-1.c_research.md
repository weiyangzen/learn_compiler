# Research: sources/gcc/gcc/testsuite/gcc.dg/builtin-complex-err-1.c

## Purpose
This file is a GCC `gcc.dg` testcase for `__builtin_complex` operand validation and error reporting. Its primary harness contract is `compile`, so the file is meant to validate compiler behavior through successful translation or expected diagnostics rather than through reusable application logic. The executable surface is concentrated in f. The motivating note in the file is `Test __builtin_complex errors.`. DejaGnu directives further shape the scenario with dg-do: compile, dg-options: -std=c11 -pedantic-errors, dg-error: not constant, not of real binary floating-point type, different types, wrong number of arguments, cannot take address.

## Important APIs/Data Structures
- Function definitions under test: f.
- Declared helper or external entry points: __builtin_complex.
- File-scope objects that preserve state or expected values: d, dc, dc2, fc, fc2, fc3.
- Compiler builtins referenced explicitly: __builtin_complex.

## Control Flow
Control reaches the interesting behavior through f. The file is close to straight-line code, which is typical for reduced compiler reproducers that isolate one transform or diagnostic path. For compile-only or diagnostic cases, control-flow structure is secondary to whether the front end or optimizer accepts and lowers the construct correctly.

## Dependencies
- Header dependencies: none; the source relies on builtin syntax, implicit declarations in the testsuite style, or locally declared helpers.
- Library-facing calls visible in the source: none beyond the implicit startup/runtime environment expected by the DejaGnu harness.
- GCC builtin dependencies: __builtin_complex.
- Harness dependencies from directives: dg-do: compile, dg-options: -std=c11 -pedantic-errors, dg-error: not constant, not of real binary floating-point type, different types, wrong number of arguments, cannot take address.

## Integration Points
The file integrates with GCC's `gcc.dg` harness through inline DejaGnu metadata, with `compile` acting as the primary execution mode. The source path `sources/gcc/gcc/testsuite/gcc.dg/builtin-complex-err-1.c` is itself a stable testsuite identity used by GCC regression infrastructure and by bug references embedded in comments.

## Risks
Direct builtin usage couples the testcase to front-end folding rules and backend expansion paths, so regressions may appear even when ordinary C code is unaffected. Diagnostic tests are sensitive to wording and phase changes: a correct compiler fix can still break the testcase if messages move or become more precise.

## Test/Build Signals
Build/test signal summary: 26 source lines, 850 bytes, 3 directive categories, mode `compile`. Expected diagnostics are embedded inline, so the compile log is part of the oracle.
