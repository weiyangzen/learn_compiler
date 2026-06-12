# Research: sources/gcc/gcc/testsuite/gcc.dg/builtin-bswap-7.c

## Purpose
This file is a GCC `gcc.dg` testcase for byte-swap builtins, constant folding, and instruction selection. Its primary harness contract is `compile`, so the file is meant to validate compiler behavior through successful translation or expected diagnostics rather than through reusable application logic. The executable surface is concentrated in foo1, foo2, foo3, foo4. DejaGnu directives further shape the scenario with dg-do: compile { target arm*-*-* alpha*-*-* ia64*-*-* i?86-*-* x86_64-*-* s390x-*-* powerpc*-*-* rs6000-*-*, dg-options: -O -fdump-rtl-combine, dg-additional-options: --param logical-op-non-short-circuit=0, dg-require-effective-target: stdint_types, lp64, dg-final: { scan-rtl-dump-not "bswapdi" "combine.

## Important APIs/Data Structures
- Function definitions under test: foo1, foo2, foo3, foo4.
- Preprocessor helpers shaping the testcase: BS.
- Compiler builtins referenced explicitly: __builtin_bswap64.

## Control Flow
Control reaches the interesting behavior through foo1, foo2, foo3, foo4. Visible control constructs include 4 `if` occurrences, 9 `return` occurrences. For compile-only or diagnostic cases, control-flow structure is secondary to whether the front end or optimizer accepts and lowers the construct correctly.

## Dependencies
- Header dependencies: <stdint.h>.
- Library-facing calls visible in the source: none beyond the implicit startup/runtime environment expected by the DejaGnu harness.
- GCC builtin dependencies: __builtin_bswap64.
- Harness dependencies from directives: dg-do: compile { target arm*-*-* alpha*-*-* ia64*-*-* i?86-*-* x86_64-*-* s390x-*-* powerpc*-*-* rs6000-*-*, dg-options: -O -fdump-rtl-combine, dg-additional-options: --param logical-op-non-short-circuit=0, dg-require-effective-target: stdint_types, lp64, dg-final: { scan-rtl-dump-not "bswapdi" "combine.

## Integration Points
The file integrates with GCC's `gcc.dg` harness through inline DejaGnu metadata, with `compile` acting as the primary execution mode. `dg-final` checks extend integration beyond parsing or execution into assembler or dump-file inspection, so expected code shape is part of the contract. Target-gating directives make backend capability, ABI traits, or assembler support explicit prerequisites for meaningful results. Bit-manipulation builtin tests integrate with backend optabs and combine patterns because successful lowering is often validated through final scan directives or runtime value checks. The source path `sources/gcc/gcc/testsuite/gcc.dg/builtin-bswap-7.c` is itself a stable testsuite identity used by GCC regression infrastructure and by bug references embedded in comments.

## Risks
Direct builtin usage couples the testcase to front-end folding rules and backend expansion paths, so regressions may appear even when ordinary C code is unaffected.

## Test/Build Signals
Build/test signal summary: 42 source lines, 913 bytes, 5 directive categories, mode `compile`. Post-build scan directives mean assembler or dump output is part of the success signal.
