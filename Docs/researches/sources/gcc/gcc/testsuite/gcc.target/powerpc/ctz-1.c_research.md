# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/ctz-1.c

## Purpose

`ctz-1.c` is a PowerPC testsuite case that captures one target feature, regression, or code-generation expectation for GCC.

## Important APIs/Data Structures

The key tested API surface is __builtin_ctz, __builtin_ctzl, __builtin_ctzll. Important local helpers/functions are i_trailing_zero, l_trailing_zero, ll_trailing_zero.

## Control Flow

Control flow is intentionally minimal. The test exposes a small function or declaration pattern that drives one optimizer/backend decision, and the final DejaGnu checks validate the resulting dump or assembly.

## Dependencies

Effective-target gates: dg-require-effective-target powerpc_p9modulo_ok . Option dependencies: dg-options "-mdejagnu-cpu=power9 -O2" .

## Integration Points

Integration is through GCC's PowerPC builtin tables and expander logic: the source uses the user-facing builtin or vector API, and the test asserts the backend lowers it to the intended ISA-specific instruction sequence or rejects it when the CPU/mode contract is not met.

## Risks

The biggest risk is pattern fragility. Many assertions are tied to exact instruction mnemonics or dump substrings, so harmless backend reshaping can fail the test if GCC still produces correct code through a different but equivalent sequence.

## Test/Build Signals

Hardware/ABI gating: dg-require-effective-target powerpc_p9modulo_ok . Compilation options: dg-options "-mdejagnu-cpu=power9 -O2" . Final pass/fail signals come from: /* { dg-final { scan-assembler     "cnttzw " } } */, /* { dg-final { scan-assembler     "cnttzd " } } */, /* { dg-final { scan-assembler-not "cntlzw " } } */, /* { dg-final { scan-assembler-not "cntlzd " } } */.
