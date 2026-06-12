# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/convert-fp-128.c

## Purpose

`convert-fp-128.c` is a PowerPC testsuite case that captures one target feature, regression, or code-generation expectation for GCC.

## Important APIs/Data Structures

Notable local data structures or type aliases include float.

## Control Flow

Macro expansion is the key control flow here. `conv`, `conv1`, and `conv2` generate a dense matrix of one-step conversion functions, and the test then relies on final assembly scans to verify whether GCC uses helper calls or direct instructions for each mode pairing.

## Dependencies

Effective-target gates: dg-require-effective-target longdouble128 , dg-require-effective-target dfp . Option dependencies: dg-options "-O2" .

## Integration Points

The source integrates with the GCC testsuite by presenting a compact reproducer for one PowerPC backend behavior. DejaGnu compiles, assembles, links, or runs the file under the encoded target options and then matches the expected low-level signal.

## Risks

The biggest risk is pattern fragility. Many assertions are tied to exact instruction mnemonics or dump substrings, so harmless backend reshaping can fail the test if GCC still produces correct code through a different but equivalent sequence. The conversion-matrix tests are especially sensitive because one missing helper call count often means an entire family of mode conversions regressed.

## Test/Build Signals

Hardware/ABI gating: dg-require-effective-target longdouble128 , dg-require-effective-target dfp . Compilation options: dg-options "-O2" . Final pass/fail signals come from: /* { dg-final { scan-assembler-times {\mbl\M} 24 { target { ! hard_dfp } } } } */, /* { dg-final { scan-assembler-times {\mbl\M} 19 { target { hard_dfp && { ! ppc_float128 } } } } } */, /* { dg-final { scan-assembler-times {\mbl\M} 30 { target { hard_dfp && { ppc_float128 && { ! ppc_float128_insns } } } } } } */, /* { dg-final { scan-assembler-times {\mbl\M} 26 { target { hard_dfp && { ppc_float128 && { ppc_float128_insns } } } } } } */, and 50 more.
