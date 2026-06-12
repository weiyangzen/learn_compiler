# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/cell_builtin-5.c

## Purpose

`cell_builtin-5.c` is a Cell/AltiVec builtin lowering test that maps overloaded load/store entry points onto one specific backend instruction family.

## Important APIs/Data Structures

The key tested API surface is __builtin_altivec_stvlx, __builtin_vec_stvlx. Notable local data structures or type aliases include __vector, signed, unsigned, float. Important local helpers/functions are sc1, slx01, slx02, slx03, slx04, slx05, slx06, slx07, slx08, slx09, and 9 more.

## Control Flow

Control flow is intentionally minimal. The test exposes a small function or declaration pattern that drives one optimizer/backend decision, and the final DejaGnu checks validate the resulting dump or assembly.

## Dependencies

Included headers: altivec.h. Effective-target gates: dg-require-effective-target powerpc_altivec . Option dependencies: dg-options "-O2 -maltivec -mdejagnu-cpu=cell" .

## Integration Points

Integration is through GCC's PowerPC builtin tables and expander logic: the source uses the user-facing builtin or vector API, and the test asserts the backend lowers it to the intended ISA-specific instruction sequence or rejects it when the CPU/mode contract is not met.

## Risks

The biggest risk is pattern fragility. Many assertions are tied to exact instruction mnemonics or dump substrings, so harmless backend reshaping can fail the test if GCC still produces correct code through a different but equivalent sequence.

## Test/Build Signals

Hardware/ABI gating: dg-require-effective-target powerpc_altivec . Compilation options: dg-options "-O2 -maltivec -mdejagnu-cpu=cell" . Final pass/fail signals come from: /* { dg-final { scan-assembler-times "stvlx" 19 } } */.
