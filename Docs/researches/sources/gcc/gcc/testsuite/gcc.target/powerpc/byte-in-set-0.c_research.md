# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/byte-in-set-0.c

## Purpose

`byte-in-set-0.c` exists to validate a PowerPC target-specific behavior. The file's own comments describe it as: This test should succeed only on 64-bit configurations.

## Important APIs/Data Structures

The key tested API surface is __builtin_byte_in_set. Important local helpers/functions are test_byte_in_set.

## Control Flow

Control flow is intentionally minimal. The test exposes a small function or declaration pattern that drives one optimizer/backend decision, and the final DejaGnu checks validate the resulting dump or assembly.

## Dependencies

Included headers: altivec.h. Effective-target gates: dg-require-effective-target lp64 , dg-require-effective-target powerpc_vsx . Option dependencies: dg-options "-mdejagnu-cpu=power9 -mvsx" .

## Integration Points

Integration is through GCC's PowerPC builtin tables and expander logic: the source uses the user-facing builtin or vector API, and the test asserts the backend lowers it to the intended ISA-specific instruction sequence or rejects it when the CPU/mode contract is not met.

## Risks

The biggest risk is pattern fragility. Many assertions are tied to exact instruction mnemonics or dump substrings, so harmless backend reshaping can fail the test if GCC still produces correct code through a different but equivalent sequence.

## Test/Build Signals

Primary harness mode: dg-do compile . Hardware/ABI gating: dg-require-effective-target lp64 , dg-require-effective-target powerpc_vsx . Compilation options: dg-options "-mdejagnu-cpu=power9 -mvsx" . Final pass/fail signals come from: /* { dg-final { scan-assembler "cmpeqb" } } */, /* { dg-final { scan-assembler "setb" } } */.
