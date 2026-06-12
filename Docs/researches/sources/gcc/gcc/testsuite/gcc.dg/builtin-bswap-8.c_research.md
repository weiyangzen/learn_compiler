# Research: sources/gcc/gcc/testsuite/gcc.dg/builtin-bswap-8.c

## Purpose
This file is a GCC `gcc.dg` testcase for byte-swap builtins, constant folding, and instruction selection. Its primary harness contract is `compile`, so the file is meant to validate compiler behavior through successful translation or expected diagnostics rather than through reusable application logic. The executable surface is concentrated in foo1, foo2, foo3, foo4, foo5, foo6, and 1 more. DejaGnu directives further shape the scenario with dg-do: compile { target arm*-*-* alpha*-*-* i?86-*-* powerpc*-*-* rs6000-*-* x86_64-*-* s390*-*-*, dg-options: -O2 -fdump-rtl-combine, -O2 -fdump-rtl-combine -march=z900" { target s390-*-*, dg-require-effective-target: stdint_types, dg-final: { scan-rtl-dump-not "bswapsi" "combine.

## Important APIs/Data Structures
- Function definitions under test: foo1, foo2, foo3, foo4, foo5, foo6, and 1 more.
- Declared helper or external entry points: BS.
- Preprocessor helpers shaping the testcase: BS.
- Compiler builtins referenced explicitly: __builtin_bswap32.

## Control Flow
Control reaches the interesting behavior through foo1, foo2, foo3, foo4, foo5, foo6, and 1 more. Visible control constructs include 7 `return` occurrences. For compile-only or diagnostic cases, control-flow structure is secondary to whether the front end or optimizer accepts and lowers the construct correctly.

## Dependencies
- Header dependencies: <stdint.h>.
- Library-facing calls visible in the source: none beyond the implicit startup/runtime environment expected by the DejaGnu harness.
- GCC builtin dependencies: __builtin_bswap32.
- Harness dependencies from directives: dg-do: compile { target arm*-*-* alpha*-*-* i?86-*-* powerpc*-*-* rs6000-*-* x86_64-*-* s390*-*-*, dg-options: -O2 -fdump-rtl-combine, -O2 -fdump-rtl-combine -march=z900" { target s390-*-*, dg-require-effective-target: stdint_types, dg-final: { scan-rtl-dump-not "bswapsi" "combine.

## Integration Points
The file integrates with GCC's `gcc.dg` harness through inline DejaGnu metadata, with `compile` acting as the primary execution mode. `dg-final` checks extend integration beyond parsing or execution into assembler or dump-file inspection, so expected code shape is part of the contract. Target-gating directives make backend capability, ABI traits, or assembler support explicit prerequisites for meaningful results. Bit-manipulation builtin tests integrate with backend optabs and combine patterns because successful lowering is often validated through final scan directives or runtime value checks. The source path `sources/gcc/gcc/testsuite/gcc.dg/builtin-bswap-8.c` is itself a stable testsuite identity used by GCC regression infrastructure and by bug references embedded in comments.

## Risks
Direct builtin usage couples the testcase to front-end folding rules and backend expansion paths, so regressions may appear even when ordinary C code is unaffected.

## Test/Build Signals
Build/test signal summary: 45 source lines, 876 bytes, 4 directive categories, mode `compile`. Post-build scan directives mean assembler or dump output is part of the success signal.
