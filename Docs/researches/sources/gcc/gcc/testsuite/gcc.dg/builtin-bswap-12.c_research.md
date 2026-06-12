# Research: sources/gcc/gcc/testsuite/gcc.dg/builtin-bswap-12.c

## Purpose
This file is a GCC `gcc.dg` testcase for byte-swap builtins, constant folding, and instruction selection. Its primary harness contract is `run`, so the file is meant to validate compiler behavior through runtime execution rather than through reusable application logic. The executable surface is concentrated in main. The motivating note in the file is `Test constant folding.`. DejaGnu directives further shape the scenario with dg-do: run, dg-options: -O, dg-require-effective-target: int128, stdint_types.

## Important APIs/Data Structures
- Function definitions under test: main.
- Declared helper or external entry points: link_error.
- Compiler builtins referenced explicitly: __builtin_bswap128.

## Control Flow
Control reaches the interesting behavior through main. Visible control constructs include 1 `if`, 1 `return`. The runtime path is self-checking and encodes success as normal completion of `main` or the top-level driver.

## Dependencies
- Header dependencies: <stdint.h>.
- Library-facing calls visible in the source: none beyond the implicit startup/runtime environment expected by the DejaGnu harness.
- GCC builtin dependencies: __builtin_bswap128.
- Harness dependencies from directives: dg-do: run, dg-options: -O, dg-require-effective-target: int128, stdint_types.

## Integration Points
The file integrates with GCC's `gcc.dg` harness through inline DejaGnu metadata, with `run` acting as the primary execution mode. A local `main` function makes the testcase self-driving, so code generation, runtime semantics, and the pass/fail oracle are all packaged in one translation unit. Target-gating directives make backend capability, ABI traits, or assembler support explicit prerequisites for meaningful results. Bit-manipulation builtin tests integrate with backend optabs and combine patterns because successful lowering is often validated through final scan directives or runtime value checks. The source path `sources/gcc/gcc/testsuite/gcc.dg/builtin-bswap-12.c` is itself a stable testsuite identity used by GCC regression infrastructure and by bug references embedded in comments.

## Risks
Direct builtin usage couples the testcase to front-end folding rules and backend expansion paths, so regressions may appear even when ordinary C code is unaffected.

## Test/Build Signals
Build/test signal summary: 27 source lines, 553 bytes, 3 directive categories, mode `run`. A local driver confirms the testcase is self-checking rather than link-only.
