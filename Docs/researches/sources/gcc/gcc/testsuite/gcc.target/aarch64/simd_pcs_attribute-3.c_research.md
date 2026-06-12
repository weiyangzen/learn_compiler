# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/simd_pcs_attribute-3.c

## Purpose
This file is an ABI/vector-function-ABI test for `__simd__` and variant PCS handling. Primary entry points include `bar`, `foo`. It exercises `__simd__ / variant PCS clones`.

## Important APIs/Data Structures
Top-level functions: `bar`, `foo`. Key intrinsics/built-ins: `__simd__ / variant PCS clones`.

## Control Flow
The central control flow is loop-based. The test feeds a simple counted loop or repeated wrappers into the compiler so the backend or vectorizer has a predictable pattern to lower, then validates the resulting assembly.

## Dependencies
Harness integration relies on DejaGnu directives such as `dg-do`, `dg-options`, and `dg-final`.

## Integration Points
It exercises GCC's lowering for `__simd__ / variant PCS clones` and companion ACLE forms. Post-compilation validation is integrated directly into the testsuite via textual or regex-based inspection of emitted assembly. The PCS attribute cases tie the vectorizer's clone generation to ABI annotations in emitted assembly symbols.

## Risks
Assembler-pattern checks are brittle against benign backend changes such as register allocation, instruction selection refinements, or formatting changes in emitted mnemonics.

## Test/Build Signals
DejaGnu signals: `{ dg-do compile }`; `{ dg-options "-Ofast" }`; `{ dg-final { scan-assembler-not {\.variant_pcs\tfoo} } }`; `{ dg-final { scan-assembler-not {\.variant_pcs\t_ZGVnM1v_foo} } }`; `{ dg-final { scan-assembler-times {\.variant_pcs\t_ZGVnM2v_foo} 1 } }`; `{ dg-final { scan-assembler-not {\.variant_pcs\t_ZGVnN1v_foo} } }`; `{ dg-final { scan-assembler-times {\.variant_pcs\t_ZGVnN2v_foo} 1 } }`. Notable expected diagnostics/assembly patterns: `{ dg-final { scan-assembler-not {\.variant_pcs\tfoo} } }`; `{ dg-final { scan-assembler-not {\.variant_pcs\t_ZGVnM1v_foo} } }`; `{ dg-final { scan-assembler-times {\.variant_pcs\t_ZGVnM2v_foo} 1 } }`; `{ dg-final { scan-assembler-not {\.variant_pcs\t_ZGVnN1v_foo} } }`; `{ dg-final { scan-assembler-times {\.variant_pcs\t_ZGVnN2v_foo} 1 } }`. The main build signal is successful compile/assemble plus the directive-driven postconditions.
