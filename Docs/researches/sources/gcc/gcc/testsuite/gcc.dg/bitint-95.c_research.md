# Research: sources/gcc/gcc/testsuite/gcc.dg/bitint-95.c

## Purpose
This file is a GCC `gcc.dg` testcase for _BitInt front-end typing, lowering, ABI width handling, and optimization correctness. Its primary harness contract is `compile`, so the file is meant to validate compiler behavior through successful translation or expected diagnostics rather than through reusable application logic. The executable surface is concentrated in foo, bar, baz, qux, garply, corge. The motivating note in the file is `PR rtl-optimization/114044`. DejaGnu directives further shape the scenario with dg-do: compile { target bitint575, dg-options: -O -fno-tree-dce.

## Important APIs/Data Structures
- Function definitions under test: foo, bar, baz, qux, garply, corge.
- Declared helper or external entry points: __builtin_clzg, __builtin_ctzg, __builtin_clrsbg, __builtin_ffsg, __builtin_parityg, __builtin_popcountg.
- Compiler builtins referenced explicitly: __builtin_clzg, __builtin_ctzg, __builtin_clrsbg, __builtin_ffsg, __builtin_parityg, __builtin_popcountg.

## Control Flow
Control reaches the interesting behavior through foo, bar, baz, qux, garply, corge. The file is close to straight-line code, which is typical for reduced compiler reproducers that isolate one transform or diagnostic path. For compile-only or diagnostic cases, control-flow structure is secondary to whether the front end or optimizer accepts and lowers the construct correctly.

## Dependencies
- Header dependencies: none; the source relies on builtin syntax, implicit declarations in the testsuite style, or locally declared helpers.
- Library-facing calls visible in the source: none beyond the implicit startup/runtime environment expected by the DejaGnu harness.
- GCC builtin dependencies: __builtin_clzg, __builtin_ctzg, __builtin_clrsbg, __builtin_ffsg, __builtin_parityg, __builtin_popcountg.
- Harness dependencies from directives: dg-do: compile { target bitint575, dg-options: -O -fno-tree-dce.

## Integration Points
The file integrates with GCC's `gcc.dg` harness through inline DejaGnu metadata, with `compile` acting as the primary execution mode. The source path `sources/gcc/gcc/testsuite/gcc.dg/bitint-95.c` is itself a stable testsuite identity used by GCC regression infrastructure and by bug references embedded in comments.

## Risks
Direct builtin usage couples the testcase to front-end folding rules and backend expansion paths, so regressions may appear even when ordinary C code is unaffected.

## Test/Build Signals
Build/test signal summary: 45 source lines, 579 bytes, 2 directive categories, mode `compile`.
