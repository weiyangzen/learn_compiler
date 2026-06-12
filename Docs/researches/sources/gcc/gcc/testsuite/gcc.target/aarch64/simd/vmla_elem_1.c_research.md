# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/simd/vmla_elem_1.c

## Purpose
- Intrinsic-focused AArch64 SIMD test that exercises vector_size. The file is executed as a `compile` testsuite case.

## Important APIs/Data Structures
- Top-level test entry points are `v8hi mla8hi(v8hi v0, v8hi v1, short int v2), v8hi mls8hi(v8hi v0, v8hi v1, short int v2), v4hi mla4hi(v4hi v0, v4hi v1, short int v2), v4hi mls4hi(v4hi v0, v4hi v1, short int v2), v4si mla4si(v4si v0, v4si v1, int v2), v4si mls4si(v4si v0, v4si v1, int v2), plus 2 more generated entry points`.
- Key intrinsics/builtins under test include `vector_size`.

## Control Flow
- Each function is a direct wrapper around one intrinsic expression, keeping the generated assembly easy to match against `dg-final` expectations.

## Dependencies
- Dependencies are limited to the DejaGnu harness and the AArch64 NEON header surface.

## Integration Points
- The file integrates with GCC's AArch64 testsuite by expressing expectations through `dg-*` directives rather than through project-internal APIs.
- Assembler scans connect this source to backend instruction selection, peepholes, or absence-of-instruction guarantees.

## Risks
- Instruction-matching tests are sensitive to backend scheduling, register allocation, and pattern naming changes that preserve correctness but alter assembly text.

## Test/Build Signals
- `dg-do compile` is the primary mode signal.
- Build flags encoded in the test are `-O3`.
- Post-build validation uses `scan-assembler "mla\\tv\[0-9\]\+\\.8h, v\[0-9\]\+\\.8h, v\[0-9\]\+\\.h\\\[0\\\]"`, `scan-assembler "mls\\tv\[0-9\]\+\\.8h, v\[0-9\]\+\\.8h, v\[0-9\]\+\\.h\\\[0\\\]"`, `scan-assembler "mla\\tv\[0-9\]\+\\.4h, v\[0-9\]\+\\.4h, v\[0-9\]\+\\.h\\\[0\\\]"`, `scan-assembler "mls\\tv\[0-9\]\+\\.4h, v\[0-9\]\+\\.4h, v\[0-9\]\+\\.h\\\[0\\\]"`, plus 4 more final checks.
