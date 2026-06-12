# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/cntlzdm-0.c

## Purpose

`cntlzdm-0.c` is a PowerPC testsuite case that captures one target feature, regression, or code-generation expectation for GCC.

## Important APIs/Data Structures

The key tested API surface is __builtin_cntlzdm. Important local helpers/functions are do_cntlzdm, main.

## Control Flow

Control flow is intentionally minimal. The test exposes a small function or declaration pattern that drives one optimizer/backend decision, and the final DejaGnu checks validate the resulting dump or assembly.

## Dependencies

Effective-target gates: dg-require-effective-target lp64 . Option dependencies: dg-options "-mdejagnu-cpu=power10" .

## Integration Points

Integration is through GCC's PowerPC builtin tables and expander logic: the source uses the user-facing builtin or vector API, and the test asserts the backend lowers it to the intended ISA-specific instruction sequence or rejects it when the CPU/mode contract is not met.

## Risks

The biggest risk is pattern fragility. Many assertions are tied to exact instruction mnemonics or dump substrings, so harmless backend reshaping can fail the test if GCC still produces correct code through a different but equivalent sequence.

## Test/Build Signals

Hardware/ABI gating: dg-require-effective-target lp64 . Compilation options: dg-options "-mdejagnu-cpu=power10" . Final pass/fail signals come from: /* { dg-final { scan-assembler {\mcntlzdm\M} } } */.
