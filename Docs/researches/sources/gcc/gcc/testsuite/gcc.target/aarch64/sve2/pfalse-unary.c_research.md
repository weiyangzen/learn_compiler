# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve2/pfalse-unary.c

## Purpose
This file is an AArch64 SVE2 regression or pattern test for `pfalse-unary`. Depending on the directives in the body, it either compiles and scans generated assembly or runs a target-gated executable to confirm that the vector transformation behaves correctly on hardware.

## Important APIs/Data Structures
Headers/helper units: `"../pfalse-unary_0.h"` Key intrinsic calls: `svpfalse_b` Test macros/templates: `ALL_SIGNED`, `S_UNSIGNED`, `ALL_DATA` Locally defined macros: `M`, `XZI` Locally defined entry points/helpers: `ALL_SIGNED`

## Control Flow
The file primarily exists to compile under specific AArch64 options and then let DejaGnu scan the resulting assembly. The C control flow is intentionally lightweight because the point is to steer the compiler into a recognizable backend pattern, not to build a large functional program. Named functions involved in that flow include `ALL_SIGNED`. Macro expansion is part of the control path through `ALL_SIGNED`, `S_UNSIGNED`, `ALL_DATA`, which lets one source exercise many type or opcode variants without hand-writing every wrapper.

## Dependencies
The test depends on the GCC DejaGnu testsuite harness for `dg-do`, option injection, and final assembly or runtime checks. Source-level dependencies include `"../pfalse-unary_0.h"`. Execution or validation is also conditioned on effective-target predicates so the case only runs where the required ISA, TLS model, code model, or hardware feature is available. Because this is an SVE2-focused test, it also depends on the AArch64 backend recognizing SVE/SVE2 ACLE headers, vector modes, and instruction patterns consistently across optimization passes.

## Integration Points
It relies on shared `.x`/`.h` support files for reusable helper code, macros, or common expectations, tying this case into a broader target-specific test family. Its main integration point with the backend is the final assembler scan, which checks whether pattern recognition, instruction selection, and sometimes CFI emission matched the expected backend contract.

## Risks
The largest maintenance risk is over-specifying exact assembly syntax or instruction counts; harmless scheduling, register allocation, or spelling changes can break the test without indicating a real semantic regression.

## Test/Build Signals
Harness directives: `dg-do compile`; `dg-require-effective-target elf`; `dg-options "-O2 -march=armv9.2-a+sve+sme -funwind-tables"`; `dg-final { scan-assembler-times {\t.cfi_startproc\n\tret\n} 22 }`; `dg-final { scan-assembler-times {\t.cfi_startproc\n} 66 }`. Code-level signal comes from the presence of `ALL_SIGNED`, which is where the backend pattern or runtime expectation is exercised.
