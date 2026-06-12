# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve2/bitsel_4.c

## Purpose
This file is an AArch64 SVE2 regression or pattern test for `bitsel_4`. Depending on the directives in the body, it either compiles and scans generated assembly or runs a target-gated executable to confirm that the vector transformation behaves correctly on hardware.

## Important APIs/Data Structures
Headers/helper units: `"bitsel_1.c"` Locally defined macros: `OP`

## Control Flow
The file primarily exists to compile under specific AArch64 options and then let DejaGnu scan the resulting assembly. The C control flow is intentionally lightweight because the point is to steer the compiler into a recognizable backend pattern, not to build a large functional program.

## Dependencies
The test depends on the GCC DejaGnu testsuite harness for `dg-do`, option injection, and final assembly or runtime checks. Source-level dependencies include `"bitsel_1.c"`. Because this is an SVE2-focused test, it also depends on the AArch64 backend recognizing SVE/SVE2 ACLE headers, vector modes, and instruction patterns consistently across optimization passes.

## Integration Points
The file pulls in companion `.c` fragments directly, which means it participates in a multi-file logical test while still compiling as a single translation unit. Its main integration point with the backend is the final assembler scan, which checks whether pattern recognition, instruction selection, and sometimes CFI emission matched the expected backend contract.

## Risks
The largest maintenance risk is over-specifying exact assembly syntax or instruction counts; harmless scheduling, register allocation, or spelling changes can break the test without indicating a real semantic regression. Direct inclusion of another `.c` file increases coupling: changing helper definitions or type aliases in the companion unit can silently shift the meaning of this test.

## Test/Build Signals
Harness directives: `dg-do compile`; `dg-options "-O2 -ftree-vectorize -fdump-tree-vect-details --save-temps"`; `dg-final { scan-tree-dump-times "vectorized 1 loops in function" 4 "vect" }`; `dg-final { scan-assembler-not {\torr\tz[0-9]+\.[bhsd]} }`; `dg-final { scan-assembler-not {\tand\tz[0-9]+\.[bhsd]} }`; `dg-final { scan-assembler-not {\tnot\tz[0-9]+\.[bhsd]} }`; `dg-final { scan-assembler-times {\tbsl2n\tz[0-9]+\.d, z[0-9]+\.d, z[0-9]+\.d, z[0-9]+\.d\n} 4 }`.
