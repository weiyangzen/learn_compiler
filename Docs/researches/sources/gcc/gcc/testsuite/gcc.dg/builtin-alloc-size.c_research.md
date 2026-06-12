# Research: sources/gcc/gcc/testsuite/gcc.dg/builtin-alloc-size.c

## Purpose
This file is a GCC `gcc.dg` testcase for allocation-size inference, object-size propagation, and builtin folding. Its primary harness contract is `compile`, so the file is meant to validate compiler behavior through successful translation or expected diagnostics rather than through reusable application logic. The executable surface is concentrated in size, test_aligned_alloc, test_alloca, test_calloc, test_malloc, test_realloc. DejaGnu directives further shape the scenario with dg-do: compile, dg-additional-options: -O2 -fdump-tree-optimized, dg-final: { scan-tree-dump-not "abort" "optimized.

## Important APIs/Data Structures
- Function definitions under test: size, test_aligned_alloc, test_alloca, test_calloc, test_malloc, test_realloc.
- Declared helper or external entry points: sink.
- Compiler builtins referenced explicitly: __builtin_object_size, __builtin_aligned_alloc, __builtin_abort, __builtin_alloca, __builtin_calloc, __builtin_malloc, and 1 more.

## Control Flow
Control reaches the interesting behavior through size, test_aligned_alloc, test_alloca, test_calloc, test_malloc, test_realloc. Visible control constructs include 7 `if` occurrences, 1 `for`, 1 `case`, 1 `return`. Failure is signaled by `abort`/`__builtin_abort`, giving the testsuite an unambiguous runtime oracle.

## Dependencies
- Header dependencies: none; the source relies on builtin syntax, implicit declarations in the testsuite style, or locally declared helpers.
- Library-facing calls visible in the source: none beyond the implicit startup/runtime environment expected by the DejaGnu harness.
- GCC builtin dependencies: __builtin_object_size, __builtin_aligned_alloc, __builtin_abort, __builtin_alloca, __builtin_calloc, __builtin_malloc, and 1 more.
- Harness dependencies from directives: dg-do: compile, dg-additional-options: -O2 -fdump-tree-optimized, dg-final: { scan-tree-dump-not "abort" "optimized.

## Integration Points
The file integrates with GCC's `gcc.dg` harness through inline DejaGnu metadata, with `compile` acting as the primary execution mode. `dg-final` checks extend integration beyond parsing or execution into assembler or dump-file inspection, so expected code shape is part of the contract. The source path `sources/gcc/gcc/testsuite/gcc.dg/builtin-alloc-size.c` is itself a stable testsuite identity used by GCC regression infrastructure and by bug references embedded in comments.

## Risks
Direct builtin usage couples the testcase to front-end folding rules and backend expansion paths, so regressions may appear even when ordinary C code is unaffected.

## Test/Build Signals
Build/test signal summary: 72 source lines, 1536 bytes, 3 directive categories, mode `compile`. Post-build scan directives mean assembler or dump output is part of the success signal. Runtime assertion paths terminate with `abort`, which is the dominant failure signal for run tests.
