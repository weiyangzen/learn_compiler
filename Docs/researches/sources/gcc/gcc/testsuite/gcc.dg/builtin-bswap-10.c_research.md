# Research: sources/gcc/gcc/testsuite/gcc.dg/builtin-bswap-10.c

## Purpose
This file is a GCC `gcc.dg` testcase for byte-swap builtins, constant folding, and instruction selection. Its primary harness contract is `compile`, so the file is meant to validate compiler behavior through successful translation or expected diagnostics rather than through reusable application logic. The executable surface is concentrated in foo. DejaGnu directives further shape the scenario with dg-do: compile { target { ! int128, dg-options: -fpermissive, dg-final: { scan-assembler "__builtin_, dg-warning: implicit declaration.

## Important APIs/Data Structures
- Function definitions under test: foo.
- Declared helper or external entry points: __builtin_bswap128.
- Compiler builtins referenced explicitly: __builtin_bswap128.

## Control Flow
Control reaches the interesting behavior through foo. Visible control constructs include 1 `return`. For compile-only or diagnostic cases, control-flow structure is secondary to whether the front end or optimizer accepts and lowers the construct correctly.

## Dependencies
- Header dependencies: none; the source relies on builtin syntax, implicit declarations in the testsuite style, or locally declared helpers.
- Library-facing calls visible in the source: none beyond the implicit startup/runtime environment expected by the DejaGnu harness.
- GCC builtin dependencies: __builtin_bswap128.
- Harness dependencies from directives: dg-do: compile { target { ! int128, dg-options: -fpermissive, dg-final: { scan-assembler "__builtin_, dg-warning: implicit declaration.

## Integration Points
The file integrates with GCC's `gcc.dg` harness through inline DejaGnu metadata, with `compile` acting as the primary execution mode. `dg-final` checks extend integration beyond parsing or execution into assembler or dump-file inspection, so expected code shape is part of the contract. Bit-manipulation builtin tests integrate with backend optabs and combine patterns because successful lowering is often validated through final scan directives or runtime value checks. The source path `sources/gcc/gcc/testsuite/gcc.dg/builtin-bswap-10.c` is itself a stable testsuite identity used by GCC regression infrastructure and by bug references embedded in comments.

## Risks
Direct builtin usage couples the testcase to front-end folding rules and backend expansion paths, so regressions may appear even when ordinary C code is unaffected. Diagnostic tests are sensitive to wording and phase changes: a correct compiler fix can still break the testcase if messages move or become more precise.

## Test/Build Signals
Build/test signal summary: 8 source lines, 233 bytes, 4 directive categories, mode `compile`. Post-build scan directives mean assembler or dump output is part of the success signal. Expected diagnostics are embedded inline, so the compile log is part of the oracle.
