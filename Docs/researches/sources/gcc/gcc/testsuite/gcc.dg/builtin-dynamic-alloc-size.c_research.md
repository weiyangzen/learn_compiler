# Research: sources/gcc/gcc/testsuite/gcc.dg/builtin-dynamic-alloc-size.c

## Purpose
This file is a GCC `gcc.dg` testcase for allocation-size inference, object-size propagation, and builtin folding. Its primary harness contract is `compile`, so the file is meant to validate compiler behavior through successful translation or expected diagnostics rather than through reusable application logic. DejaGnu directives further shape the scenario with dg-do: compile, dg-additional-options: -O2 -fdump-tree-optimized, dg-final: { scan-tree-dump-not "abort" "optimized.

## Important APIs/Data Structures
- Preprocessor helpers shaping the testcase: __builtin_object_size.
- Compiler builtins referenced explicitly: __builtin_object_size, __builtin_dynamic_object_size.

## Control Flow
Control flow is minimal because the testcase is mostly a declaration or expression-level diagnostic probe. The file is close to straight-line code, which is typical for reduced compiler reproducers that isolate one transform or diagnostic path. For compile-only or diagnostic cases, control-flow structure is secondary to whether the front end or optimizer accepts and lowers the construct correctly.

## Dependencies
- Header dependencies: "builtin-alloc-size.c".
- Library-facing calls visible in the source: none beyond the implicit startup/runtime environment expected by the DejaGnu harness.
- GCC builtin dependencies: __builtin_object_size, __builtin_dynamic_object_size.
- Harness dependencies from directives: dg-do: compile, dg-additional-options: -O2 -fdump-tree-optimized, dg-final: { scan-tree-dump-not "abort" "optimized.
- This testcase also depends on the companion implementation file `builtin-alloc-size.c` via a direct include, so its semantics are intentionally layered on top of that shared fixture.

## Integration Points
The file integrates with GCC's `gcc.dg` harness through inline DejaGnu metadata, with `compile` acting as the primary execution mode. `dg-final` checks extend integration beyond parsing or execution into assembler or dump-file inspection, so expected code shape is part of the contract. The source path `sources/gcc/gcc/testsuite/gcc.dg/builtin-dynamic-alloc-size.c` is itself a stable testsuite identity used by GCC regression infrastructure and by bug references embedded in comments.

## Risks
Direct builtin usage couples the testcase to front-end folding rules and backend expansion paths, so regressions may appear even when ordinary C code is unaffected.

## Test/Build Signals
Build/test signal summary: 6 source lines, 236 bytes, 3 directive categories, mode `compile`. Post-build scan directives mean assembler or dump output is part of the success signal.
