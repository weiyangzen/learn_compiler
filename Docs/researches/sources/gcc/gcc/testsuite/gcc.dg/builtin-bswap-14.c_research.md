# Research: sources/gcc/gcc/testsuite/gcc.dg/builtin-bswap-14.c

## Purpose
This file is a GCC `gcc.dg` testcase for byte-swap builtins, constant folding, and instruction selection. Its primary harness contract is `run`, so the file is meant to validate compiler behavior through runtime execution rather than through reusable application logic. The executable surface is concentrated in rt32, test32, rt64, test64, rt16, test16, and 1 more. DejaGnu directives further shape the scenario with dg-do: run, dg-options: -O2.

## Important APIs/Data Structures
- Function definitions under test: rt32, test32, rt64, test64, rt16, test16, and 1 more.
- Declared helper or external entry points: abort, TEST32, TEST64, TEST16, test32, test64, and 1 more.
- Preprocessor helpers shaping the testcase: TEST32, TEST64, TEST16.
- GCC-specific attributes exercised directly: noinline, noclone.
- Compiler builtins referenced explicitly: __builtin_bswap32, __builtin_bswap64, __builtin_bswap16.

## Control Flow
Control reaches the interesting behavior through rt32, test32, rt64, test64, rt16, test16, and 1 more. Visible control constructs include 5 `if` occurrences, 4 `return` occurrences. Failure is signaled by `abort`/`__builtin_abort`, giving the testsuite an unambiguous runtime oracle.

## Dependencies
- Header dependencies: none; the source relies on builtin syntax, implicit declarations in the testsuite style, or locally declared helpers.
- Library-facing calls visible in the source: abort.
- GCC builtin dependencies: __builtin_bswap32, __builtin_bswap64, __builtin_bswap16.
- Harness dependencies from directives: dg-do: run, dg-options: -O2.

## Integration Points
The file integrates with GCC's `gcc.dg` harness through inline DejaGnu metadata, with `run` acting as the primary execution mode. A local `main` function makes the testcase self-driving, so code generation, runtime semantics, and the pass/fail oracle are all packaged in one translation unit. Bit-manipulation builtin tests integrate with backend optabs and combine patterns because successful lowering is often validated through final scan directives or runtime value checks. The source path `sources/gcc/gcc/testsuite/gcc.dg/builtin-bswap-14.c` is itself a stable testsuite identity used by GCC regression infrastructure and by bug references embedded in comments.

## Risks
Attribute-driven behavior can drift when inlining, IPA, or target hook behavior changes, especially for `noipa` and layout-affecting annotations. Direct builtin usage couples the testcase to front-end folding rules and backend expansion paths, so regressions may appear even when ordinary C code is unaffected.

## Test/Build Signals
Build/test signal summary: 302 source lines, 6679 bytes, 2 directive categories, mode `run`. A local driver confirms the testcase is self-checking rather than link-only. Runtime assertion paths terminate with `abort`, which is the dominant failure signal for run tests.
