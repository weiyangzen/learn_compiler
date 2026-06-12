# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/builtins-9.c

## Purpose

`builtins-9.c` exercises PowerPC vector builtin coverage around vec_pack and checks that GCC either computes the expected runtime result or emits the intended instruction pattern.

## Important APIs/Data Structures

The key tested API surface is vec_pack. Important local helpers/functions are test_pack_float.

## Control Flow

Control flow is intentionally minimal. The test exposes a small function or declaration pattern that drives one optimizer/backend decision, and the final DejaGnu checks validate the resulting dump or assembly.

## Dependencies

Included headers: altivec.h. Effective-target gates: dg-require-effective-target powerpc_vsx . Option dependencies: dg-options "-maltivec -mdejagnu-cpu=power8 -mvsx -O3" .

## Integration Points

Integration is through GCC's PowerPC builtin tables and expander logic: the source uses the user-facing builtin or vector API, and the test asserts the backend lowers it to the intended ISA-specific instruction sequence or rejects it when the CPU/mode contract is not met.

## Risks

The biggest risk is pattern fragility. Many assertions are tied to exact instruction mnemonics or dump substrings, so harmless backend reshaping can fail the test if GCC still produces correct code through a different but equivalent sequence.

## Test/Build Signals

Primary harness mode: dg-do compile . Hardware/ABI gating: dg-require-effective-target powerpc_vsx . Compilation options: dg-options "-maltivec -mdejagnu-cpu=power8 -mvsx -O3" . Final pass/fail signals come from: /* { dg-final { scan-assembler-times "vmrgew" 1 { target be } } } */, /* { dg-final { scan-assembler-times "vmrgow"  1 { target le } } } */, /* { dg-final { scan-assembler-times "xvcvdpsp"  2 } } */, /* { dg-final { scan-assembler-times "xxpermdi"  2 } } */.
