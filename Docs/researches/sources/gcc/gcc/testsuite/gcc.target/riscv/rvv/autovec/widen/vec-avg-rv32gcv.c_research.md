# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/widen/vec-avg-rv32gcv.c
## Purpose
This compile-only file checks that the average kernels from `vec-avg-template.h` lower to the expected RVV averaging instructions for the `rv32gcv` target configuration. It does not define new logic; the included template supplies the functions, and this wrapper constrains code generation through DejaGNU options and final assembler scans.

## Important APIs/Data Structures
The only source-level API is the inclusion of `vec-avg-template.h`, which emits the `vavg_TYPE` and `vavg2_TYPE` loop functions. The effective observable outputs are assembler patterns such as ` dg-final { scan-assembler-times {csrwi\s*vxrm,\s*2`, ` dg-final { scan-assembler-times {vaaddu\.vv`, ` dg-final { scan-assembler-times {vaadd\.vv` rather than runtime values. The `csrwi vxrm, 2` expectation in the scan directives captures the required rounding-mode setup for rounded averages.

## Control Flow
Compilation instantiates the template-defined functions under the architecture and ABI in the `dg-additional-options` line. After code generation, DejaGNU applies the `scan-assembler-times` directives to ensure the expected instruction count appears in the produced assembly. There is no runtime path; success or failure is decided entirely by pattern matching on compiler output.

## Dependencies
The DejaGNU driver line is `/* { dg-do compile } */`. Key test options or gating are carried by `/* { dg-additional-options "-std=c99 -fno-vect-cost-model -march=rv32gcv -mabi=ilp32d -mrvv-vector-bits=scalable" } */`. Source-level dependencies are the included headers `"vec-avg-template.h"`. Its only code dependency is the listed `vec-avg-template.h`; the rest of the behavior comes from GCC's assembler dump inspected by DejaGNU.

## Integration Points
This file pairs with `vec-avg-run.c`, which checks semantic correctness, while this wrapper checks the exact instruction family GCC chooses under RVV. Because both wrappers include the same template header, a single scalar-source change can affect both runtime behavior and the assembler signatures verified here.

## Risks
Assembler-count tests are sensitive to backend refactoring: semantically valid code generation can still fail this test if instruction selection or scheduling changes the textual pattern count. The file assumes the template still emits the same number of vectorizable functions; adding or removing one function in the template would invalidate the hard-coded counts. There is no runtime oracle here, so a pattern match alone cannot prove full numerical correctness.

## Test/Build Signals
`/* { dg-do compile } */` makes this compile-only. `/* { dg-additional-options "-std=c99 -fno-vect-cost-model -march=rv32gcv -mabi=ilp32d -mrvv-vector-bits=scalable" } */` fixes the architecture, ABI, and cost model for the code-generation check. The decisive signal is whether all `scan-assembler-times` directives match the expected instruction counts.
