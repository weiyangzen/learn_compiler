# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/const-build-1.c

## Purpose

`const-build-1.c` is a PowerPC testsuite case that captures one target feature, regression, or code-generation expectation for GCC.

## Important APIs/Data Structures

Important local helpers/functions are msk66.

## Control Flow

Control flow is intentionally minimal. The test exposes a small function or declaration pattern that drives one optimizer/backend decision, and the final DejaGnu checks validate the resulting dump or assembly.

## Dependencies

Effective-target gates: dg-require-effective-target power10_ok . Option dependencies: dg-options "-O2 -mdejagnu-cpu=power10" .

## Integration Points

The source integrates with the GCC testsuite by presenting a compact reproducer for one PowerPC backend behavior. DejaGnu compiles, assembles, links, or runs the file under the encoded target options and then matches the expected low-level signal.

## Risks

The biggest risk is pattern fragility. Many assertions are tied to exact instruction mnemonics or dump substrings, so harmless backend reshaping can fail the test if GCC still produces correct code through a different but equivalent sequence.

## Test/Build Signals

Hardware/ABI gating: dg-require-effective-target power10_ok . Compilation options: dg-options "-O2 -mdejagnu-cpu=power10" . Final pass/fail signals come from: /* { dg-final { scan-assembler-times {\mpli\M} 1 } } */, /* { dg-final { scan-assembler-not {\mli\M} } } */, /* { dg-final { scan-assembler-not {\mlis\M} } } */.
