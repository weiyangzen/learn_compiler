# Research: sources/gcc/gcc/testsuite/gcc.dg/bitint-98.c

## Purpose
This file is a GCC `gcc.dg` testcase for _BitInt front-end typing, lowering, ABI width handling, and optimization correctness. Its primary harness contract is `compile`, so the file is meant to validate compiler behavior through successful translation or expected diagnostics rather than through reusable application logic. The executable surface is concentrated in foo, bar, baz, qux, corge. The motivating note in the file is `PR middle-end/114157`. DejaGnu directives further shape the scenario with dg-do: compile { target bitint, dg-options: -O2 -std=c23 -Wno-psabi -w. Conditional compilation around `__BITINT_MAXWIDTH__` makes target bit-precision limits part of the test contract.

## Important APIs/Data Structures
- Function definitions under test: foo, bar, baz, qux, corge.
- Declared helper or external entry points: __builtin_memmove, __builtin_memcpy.
- File-scope objects that preserve state or expected values: i.
- GCC-specific attributes exercised directly: vector_size (64, vector_size (1024.
- Compiler builtins referenced explicitly: __builtin_memmove, __builtin_memcpy.

## Control Flow
Control reaches the interesting behavior through foo, bar, baz, qux, corge. Visible control constructs include 2 `if` occurrences, 1 `return`. For compile-only or diagnostic cases, control-flow structure is secondary to whether the front end or optimizer accepts and lowers the construct correctly.

## Dependencies
- Header dependencies: none; the source relies on builtin syntax, implicit declarations in the testsuite style, or locally declared helpers.
- Library-facing calls visible in the source: none beyond the implicit startup/runtime environment expected by the DejaGnu harness.
- GCC builtin dependencies: __builtin_memmove, __builtin_memcpy.
- Harness dependencies from directives: dg-do: compile { target bitint, dg-options: -O2 -std=c23 -Wno-psabi -w.

## Integration Points
The file integrates with GCC's `gcc.dg` harness through inline DejaGnu metadata, with `compile` acting as the primary execution mode. The source path `sources/gcc/gcc/testsuite/gcc.dg/bitint-98.c` is itself a stable testsuite identity used by GCC regression infrastructure and by bug references embedded in comments.

## Risks
Attribute-driven behavior can drift when inlining, IPA, or target hook behavior changes, especially for `noipa` and layout-affecting annotations. Direct builtin usage couples the testcase to front-end folding rules and backend expansion paths, so regressions may appear even when ordinary C code is unaffected. Target width gating means the exact active code path can vary by architecture, making some failures configuration-specific.

## Test/Build Signals
Build/test signal summary: 50 source lines, 890 bytes, 2 directive categories, mode `compile`.
