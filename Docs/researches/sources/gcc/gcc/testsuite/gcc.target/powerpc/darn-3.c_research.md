# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/darn-3.c

## Purpose

`darn-3.c` is a PowerPC testsuite case that captures one target feature, regression, or code-generation expectation for GCC.

## Important APIs/Data Structures

The key tested API surface is __builtin_darn_32. Important local helpers/functions are darn32, four.

## Control Flow

Control flow is intentionally minimal. The test exposes a small function or declaration pattern that drives one optimizer/backend decision, and the final DejaGnu checks validate the resulting dump or assembly.

## Dependencies

Option dependencies: dg-options "-O2 -mdejagnu-cpu=power9" .

## Integration Points

Integration is through GCC's PowerPC builtin tables and expander logic: the source uses the user-facing builtin or vector API, and the test asserts the backend lowers it to the intended ISA-specific instruction sequence or rejects it when the CPU/mode contract is not met.

## Risks

The biggest risk is pattern fragility. Many assertions are tied to exact instruction mnemonics or dump substrings, so harmless backend reshaping can fail the test if GCC still produces correct code through a different but equivalent sequence.

## Test/Build Signals

Primary harness mode: dg-do compile . Compilation options: dg-options "-O2 -mdejagnu-cpu=power9" . Final pass/fail signals come from: /* { dg-final { scan-assembler-times {(?n)\mdarn .*,0\M} 4 } } */.
