# Research: sources/gcc/gcc/testsuite/gcc.dg/builtin-bswap-13.c

## Purpose
This file is a GCC `gcc.dg` testcase for byte-swap builtins, constant folding, and instruction selection. Its primary harness contract is `compile`, so the file is meant to validate compiler behavior through successful translation or expected diagnostics rather than through reusable application logic. The executable surface is concentrated in test_s32_0_1, test_s32_0_2, test_s32_0_240, test_s32_0_255, test_s32_1_1, test_s32_7_1, and 119 more. DejaGnu directives further shape the scenario with dg-do: compile, dg-options: -O2 -fdump-tree-optimized, dg-final: { scan-tree-dump-not "__builtin_bswap" "optimized.

## Important APIs/Data Structures
- Function definitions under test: test_s32_0_1, test_s32_0_2, test_s32_0_240, test_s32_0_255, test_s32_1_1, test_s32_7_1, and 119 more.
- Preprocessor helpers shaping the testcase: int.
- Compiler builtins referenced explicitly: __builtin_bswap32, __builtin_bswap64, __builtin_bswap16, __builtin_bswap.

## Control Flow
Control reaches the interesting behavior through test_s32_0_1, test_s32_0_2, test_s32_0_240, test_s32_0_255, test_s32_1_1, test_s32_7_1, and 119 more. Visible control constructs include 1 `if`, 125 `return` occurrences. For compile-only or diagnostic cases, control-flow structure is secondary to whether the front end or optimizer accepts and lowers the construct correctly.

## Dependencies
- Header dependencies: none; the source relies on builtin syntax, implicit declarations in the testsuite style, or locally declared helpers.
- Library-facing calls visible in the source: none beyond the implicit startup/runtime environment expected by the DejaGnu harness.
- GCC builtin dependencies: __builtin_bswap32, __builtin_bswap64, __builtin_bswap16, __builtin_bswap.
- Harness dependencies from directives: dg-do: compile, dg-options: -O2 -fdump-tree-optimized, dg-final: { scan-tree-dump-not "__builtin_bswap" "optimized.

## Integration Points
The file integrates with GCC's `gcc.dg` harness through inline DejaGnu metadata, with `compile` acting as the primary execution mode. `dg-final` checks extend integration beyond parsing or execution into assembler or dump-file inspection, so expected code shape is part of the contract. Bit-manipulation builtin tests integrate with backend optabs and combine patterns because successful lowering is often validated through final scan directives or runtime value checks. The source path `sources/gcc/gcc/testsuite/gcc.dg/builtin-bswap-13.c` is itself a stable testsuite identity used by GCC regression infrastructure and by bug references embedded in comments.

## Risks
Direct builtin usage couples the testcase to front-end folding rules and backend expansion paths, so regressions may appear even when ordinary C code is unaffected.

## Test/Build Signals
Build/test signal summary: 333 source lines, 10312 bytes, 3 directive categories, mode `compile`. Post-build scan directives mean assembler or dump output is part of the success signal.
