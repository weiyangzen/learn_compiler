# Research: sources/gcc/gcc/testsuite/gcc.dg/builtin-arith-overflow-4.c

## Purpose
This file is a GCC `gcc.dg` testcase for overflow-detecting arithmetic builtins across folding, diagnostics, and code generation. Its primary harness contract is `compile`, so the file is meant to validate compiler behavior through successful translation or expected diagnostics rather than through reusable application logic. The executable surface is concentrated in f1, f2, f3, f4, f5, f6. The motivating note in the file is `PR c/90628`. DejaGnu directives further shape the scenario with dg-do: compile, dg-options: -fpermissive, dg-error: argument 3 in call to function '__builtin_add_overflow' has pointer to '_Atomic' type, argument 3 in call to function '__builtin_sub_overflow' has pointer to '_Atomic' type, argument 3 in call to function '__builtin_mul_overflow' has pointer to '_Atomic' type, dg-warning: passing argument 3 of '__builtin_sadd_overflow' from incompatible pointer type, passing argument 3 of '__builtin_ssubl_overflow' from incompatible pointer type, passing argument 3 of '__builtin_smulll_overflow' from incompatible pointer type.

## Important APIs/Data Structures
- Function definitions under test: f1, f2, f3, f4, f5, f6.
- Declared helper or external entry points: __builtin_add_overflow, __builtin_sub_overflow, __builtin_mul_overflow, __builtin_sadd_overflow, __builtin_ssubl_overflow, __builtin_smulll_overflow.
- File-scope objects that preserve state or expected values: a, d, g.
- Compiler builtins referenced explicitly: __builtin_add_overflow, __builtin_sub_overflow, __builtin_mul_overflow, __builtin_sadd_overflow, __builtin_ssubl_overflow, __builtin_smulll_overflow.

## Control Flow
Control reaches the interesting behavior through f1, f2, f3, f4, f5, f6. The file is close to straight-line code, which is typical for reduced compiler reproducers that isolate one transform or diagnostic path. For compile-only or diagnostic cases, control-flow structure is secondary to whether the front end or optimizer accepts and lowers the construct correctly.

## Dependencies
- Header dependencies: none; the source relies on builtin syntax, implicit declarations in the testsuite style, or locally declared helpers.
- Library-facing calls visible in the source: none beyond the implicit startup/runtime environment expected by the DejaGnu harness.
- GCC builtin dependencies: __builtin_add_overflow, __builtin_sub_overflow, __builtin_mul_overflow, __builtin_sadd_overflow, __builtin_ssubl_overflow, __builtin_smulll_overflow.
- Harness dependencies from directives: dg-do: compile, dg-options: -fpermissive, dg-error: argument 3 in call to function '__builtin_add_overflow' has pointer to '_Atomic' type, argument 3 in call to function '__builtin_sub_overflow' has pointer to '_Atomic' type, argument 3 in call to function '__builtin_mul_overflow' has pointer to '_Atomic' type, dg-warning: passing argument 3 of '__builtin_sadd_overflow' from incompatible pointer type, passing argument 3 of '__builtin_ssubl_overflow' from incompatible pointer type, passing argument 3 of '__builtin_smulll_overflow' from incompatible pointer type.

## Integration Points
The file integrates with GCC's `gcc.dg` harness through inline DejaGnu metadata, with `compile` acting as the primary execution mode. The source path `sources/gcc/gcc/testsuite/gcc.dg/builtin-arith-overflow-4.c` is itself a stable testsuite identity used by GCC regression infrastructure and by bug references embedded in comments.

## Risks
Direct builtin usage couples the testcase to front-end folding rules and backend expansion paths, so regressions may appear even when ordinary C code is unaffected. Diagnostic tests are sensitive to wording and phase changes: a correct compiler fix can still break the testcase if messages move or become more precise.

## Test/Build Signals
Build/test signal summary: 43 source lines, 1138 bytes, 4 directive categories, mode `compile`. Expected diagnostics are embedded inline, so the compile log is part of the oracle.
