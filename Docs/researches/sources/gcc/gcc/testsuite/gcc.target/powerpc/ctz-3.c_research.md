# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/ctz-3.c

## Purpose

`ctz-3.c` is a PowerPC testsuite case that captures one target feature, regression, or code-generation expectation for GCC.

## Important APIs/Data Structures

The file is mostly declarative; its important structures are the local declarations themselves and the DejaGnu directives that constrain how GCC must compile them.

## Control Flow

Control flow is intentionally minimal. The test exposes a small function or declaration pattern that drives one optimizer/backend decision, and the final DejaGnu checks validate the resulting dump or assembly.

## Dependencies

Effective-target gates: dg-require-effective-target powerpc_vsx . Option dependencies: dg-options "-mdejagnu-cpu=power9 -mvsx -O2 -ftree-vectorize -fvect-cost-model=dynamic -fno-unroll-loops -fno-unroll-all-loops" .

## Integration Points

Integration is through GCC's PowerPC builtin tables and expander logic: the source uses the user-facing builtin or vector API, and the test asserts the backend lowers it to the intended ISA-specific instruction sequence or rejects it when the CPU/mode contract is not met.

## Risks

The biggest risk is pattern fragility. Many assertions are tied to exact instruction mnemonics or dump substrings, so harmless backend reshaping can fail the test if GCC still produces correct code through a different but equivalent sequence.

## Test/Build Signals

Hardware/ABI gating: dg-require-effective-target powerpc_vsx . Compilation options: dg-options "-mdejagnu-cpu=power9 -mvsx -O2 -ftree-vectorize -fvect-cost-model=dynamic -fno-unroll-loops -fno-unroll-all-loops" . Final pass/fail signals come from: /* { dg-final { scan-assembler-times "vctzw" 2 } } */, /* { dg-final { scan-assembler-not "cnttzd" } } */, /* { dg-final { scan-assembler-not "cnttzw" } } */.
