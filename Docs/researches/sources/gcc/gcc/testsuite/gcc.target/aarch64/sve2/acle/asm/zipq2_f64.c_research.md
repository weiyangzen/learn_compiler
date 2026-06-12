# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve2/acle/asm/zipq2_f64.c

## Purpose
This file checks that the SVE2 ACLE wrapper for `svzipq2_f64` lowers to the expected AArch64 instruction sequence. The test is primarily about front-end intrinsic mapping and register-allocation-sensitive assembly shape rather than algorithmic correctness.

## Important APIs/Data Structures
Headers/helper units: `"test_sve_acle.h"` Key intrinsic calls: `svzipq2_f64`, `svzipq2` Test macros/templates: `TEST_UNIFORM_Z` Visible vector/scalar types: `svfloat64_t`

## Control Flow
The file is mostly declarative: comment blocks specify the expected assembler regex, and macro-generated functions exercise tied and untied register forms so `check-function-bodies` can compare the emitted instruction stream against the embedded patterns. Macro expansion is part of the control path through `TEST_UNIFORM_Z`, which lets one source exercise many type or opcode variants without hand-writing every wrapper.

## Dependencies
The test depends on the GCC DejaGnu testsuite harness for `dg-do`, option injection, and final assembly or runtime checks. Source-level dependencies include `"test_sve_acle.h"`. Execution or validation is also conditioned on effective-target predicates so the case only runs where the required ISA, TLS model, code model, or hardware feature is available. Because this is an SVE2-focused test, it also depends on the AArch64 backend recognizing SVE/SVE2 ACLE headers, vector modes, and instruction patterns consistently across optimization passes.

## Integration Points
It integrates with the shared `check-function-bodies` mechanism, so the inline comment regexes become the contract between the source and GCC’s emitted assembly. It relies on shared `.x`/`.h` support files for reusable helper code, macros, or common expectations, tying this case into a broader target-specific test family.

## Risks
The largest maintenance risk is over-specifying exact assembly syntax or instruction counts; harmless scheduling, register allocation, or spelling changes can break the test without indicating a real semantic regression.

## Test/Build Signals
Harness directives: `dg-do assemble { target aarch64_asm_sve2p1_ok }`; `dg-do compile { target { ! aarch64_asm_sve2p1_ok } }`. Inline comments further document expected behavior, for example: `zipq2_f64_tied1:` | `	zipq2	z0\.d, z0\.d, z1\.d` | `	trn2	z0\.d, z0\.d, z1\.d`.
