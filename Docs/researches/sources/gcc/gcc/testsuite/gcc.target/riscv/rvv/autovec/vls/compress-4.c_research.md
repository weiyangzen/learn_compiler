# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/vls/compress-4.c

## Purpose
This file is a VLS harness for a compress test. It recompiles the included `../vls-vlmax` test body with VLS-oriented flags, then checks that the generated assembly still uses RVV compress instructions with the expected fallback or packing shape.

## Important APIs/Data Structures
There is no local macro API beyond the single include; the wrapper API is effectively the DejaGnu directives plus the included sibling source. Important structure is the inclusion boundary between the VLS wrapper and the shared `../vls-vlmax` test body, plus the expected instruction-count contract in the local `dg-final` directives key backend APIs from the test perspective are the RVV mnemonics matched by the scan directives, especially `vcompress.vm`, `vslideup`.
 No local macro instantiations appear in this file; it acts as a wrapper around an included sibling test.

## Control Flow
Control flow in the local file is minimal: DejaGnu compiles this wrapper, the preprocessor inlines the sibling `../vls-vlmax` source, and the final scan directives check whether the resulting assembly contains the required `vcompress.vm` counts and, where specified, `vslideup` reshaping. There are no runtime branches here; the interesting control flow is whatever the included test body contributes.

## Dependencies
Preprocessor dependency: `#include "../vls-vlmax/compress-4.c"`. Compile-time dependencies: RV64/RVV ISA string `rv64gcv_zvfhmin`, ABI `lp64d`, LMUL cap `m8`. Test harness dependency: GCC DejaGnu `dg-do`, `dg-options`, and `dg-final` directives must be understood by the testsuite driver.

## Integration Points
Integration is through the GCC testsuite path for `gcc.target/riscv/rvv/autovec/vls`. This wrapper reuses a sibling source from `../vls-vlmax`, so it ties the shared compress kernel to the VLS configuration and contributes only the VLS-specific instruction-count expectations.

## Risks
Because the algorithm body lives in an included sibling file, a future change in that shared source can alter this test’s meaning without changing the local wrapper. The test is instruction-count sensitive; backend improvements that legitimately change `vcompress.vm` or `vslideup` counts may require expectation updates.

## Test/Build Signals
Build signal: the file is compile-only (`dg-do compile`), so success means GCC accepts the source under the RVV target flags and produces assembly. Assembly signal: expected patterns include `vcompress.vm` x11, `vslideup` x11.
