# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve2/average_1.c

## Purpose
This file is an AArch64 SVE2 regression or pattern test for `average_1`. Depending on the directives in the body, it either compiles and scans generated assembly or runs a target-gated executable to confirm that the vector transformation behaves correctly on hardware.

## Important APIs/Data Structures
Headers/helper units: `<stdint.h>` Test macros/templates: `AVERAGE` Locally defined macros: `AVERAGE` Visible vector/scalar types: `int8_t`, `int64_t`, `int16_t`, `int32_t`, `uint8_t`, `uint64_t`, `uint16_t`, `uint32_t` Locally defined entry points/helpers: `AVERAGE`

## Control Flow
The file primarily exists to compile under specific AArch64 options and then let DejaGnu scan the resulting assembly. The C control flow is intentionally lightweight because the point is to steer the compiler into a recognizable backend pattern, not to build a large functional program. Named functions involved in that flow include `AVERAGE`. Macro expansion is part of the control path through `AVERAGE`, which lets one source exercise many type or opcode variants without hand-writing every wrapper.

## Dependencies
The test depends on the GCC DejaGnu testsuite harness for `dg-do`, option injection, and final assembly or runtime checks. Source-level dependencies include `<stdint.h>`. Because this is an SVE2-focused test, it also depends on the AArch64 backend recognizing SVE/SVE2 ACLE headers, vector modes, and instruction patterns consistently across optimization passes.

## Integration Points
Its main integration point with the backend is the final assembler scan, which checks whether pattern recognition, instruction selection, and sometimes CFI emission matched the expected backend contract.

## Risks
The largest maintenance risk is over-specifying exact assembly syntax or instruction counts; harmless scheduling, register allocation, or spelling changes can break the test without indicating a real semantic regression.

## Test/Build Signals
Harness directives: `dg-do compile`; `dg-options "-O2 -ftree-vectorize -fdump-tree-vect-details --save-temps"`; `dg-final { scan-tree-dump-times "vectorized 1 loops in function" 12 "vect" }`; `dg-final { scan-assembler-times {\tshadd\tz[0-9]+\.b, p[0-7]/m, z[0-9]+\.b, z[0-9]+\.b\n} 1 }`; `dg-final { scan-assembler-times {\tshadd\tz[0-9]+\.h, p[0-7]/m, z[0-9]+\.h, z[0-9]+\.h\n} 1 }`; `dg-final { scan-assembler-times {\tshadd\tz[0-9]+\.s, p[0-7]/m, z[0-9]+\.s, z[0-9]+\.s\n} 1 }`; `dg-final { scan-assembler-times {\tuhadd\tz[0-9]+\.b, p[0-7]/m, z[0-9]+\.b, z[0-9]+\.b\n} 1 }`; `dg-final { scan-assembler-times {\tuhadd\tz[0-9]+\.h, p[0-7]/m, z[0-9]+\.h, z[0-9]+\.h\n} 1 }`; `dg-final { scan-assembler-times {\tuhadd\tz[0-9]+\.s, p[0-7]/m, z[0-9]+\.s, z[0-9]+\.s\n} 1 }`; `dg-final { scan-assembler-times {\tsrhadd\tz[0-9]+\.b, p[0-7]/m, z[0-9]+\.b, z[0-9]+\.b\n} 1 }`. Code-level signal comes from the presence of `AVERAGE`, which is where the backend pattern or runtime expectation is exercised.
