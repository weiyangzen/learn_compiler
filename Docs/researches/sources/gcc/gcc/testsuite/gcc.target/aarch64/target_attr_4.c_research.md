# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/target_attr_4.c

## Purpose
This file is an AArch64 backend test for `target_attr_4` in the GCC testsuite. It captures a specific code-generation, ABI, or runtime contract that the AArch64 port must continue to satisfy.

## Important APIs/Data Structures
Headers/helper units: `"arm_acle.h"` Visible vector/scalar types: `uint32_t`, `uint8_t` Locally defined entry points/helpers: `foo`, `fooarch`, `foocpu`

## Control Flow
The file primarily exists to compile under specific AArch64 options and then let DejaGnu scan the resulting assembly. The C control flow is intentionally lightweight because the point is to steer the compiler into a recognizable backend pattern, not to build a large functional program. Named functions involved in that flow include `foo`, `fooarch`, `foocpu`.

## Dependencies
The test depends on the GCC DejaGnu testsuite harness for `dg-do`, option injection, and final assembly or runtime checks. Source-level dependencies include `"arm_acle.h"`.

## Integration Points
It relies on shared `.x`/`.h` support files for reusable helper code, macros, or common expectations, tying this case into a broader target-specific test family. Its main integration point with the backend is the final assembler scan, which checks whether pattern recognition, instruction selection, and sometimes CFI emission matched the expected backend contract.

## Risks
The largest maintenance risk is over-specifying exact assembly syntax or instruction counts; harmless scheduling, register allocation, or spelling changes can break the test without indicating a real semantic regression. This case is tied to backend option parsing, relocation models, or target attributes, so platform-specific defaults can invalidate assumptions if toolchain configuration changes.

## Test/Build Signals
Harness directives: `dg-do assemble`; `dg-options "-O2 -march=armv8-a+nocrc -mcpu=generic -save-temps"`; `dg-final { scan-assembler-times "crc32b\tw..?, w..?, w..?\n" 3 }`. Code-level signal comes from the presence of `foo`, `fooarch`, `foocpu`, which is where the backend pattern or runtime expectation is exercised. Inline comments further document expected behavior, for example: `Check that enabling an ISA feature using an attribute in a file` | `compiled without that attribute works.`.
