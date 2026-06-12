# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/builtin/strncmp.c

## Purpose
This is a compile-focused RVV autovectorization test for strncmp builtin expansion. It feeds a specific loop idiom to GCC under RISC-V vector options and uses scan directives on assembler or tree dumps to confirm the intended lowering path.

## Important APIs/Data Structures
Primary scalar types covered: int, char.

## Control Flow
Most executable structure is implicit, either because the file is mostly directives or because included templates provide the loop bodies. There is no standalone runtime driver here; the file succeeds by compiling to the expected internal form or machine instructions.

## Dependencies
Relevant DejaGnu options: { dg-additional-options "-O3 -minline-strncmp" }

## Integration Points
It integrates as a compile-only GCC testsuite case whose external contract is the emitted RVV opcode mix or optimized dump markers.

## Risks
The test is coupled to a specific optimization shape, so backend cleanup or naming changes can break it even when user-visible semantics remain correct. Builtin tests depend on front-end recognition and inlining flags in addition to RVV lowering, so option drift can move the code onto a different implementation path.

## Test/Build Signals
DejaGnu directives: { dg-do compile { target { riscv_v } } }; { dg-additional-options "-O3 -minline-strncmp" }; { dg-final { scan-assembler-times "vle8ff" 2 } }; { dg-final { scan-assembler-times "vfirst.m" 1 } } Key build/test checks: { dg-final { scan-assembler-times "vle8ff" 2 } } | { dg-final { scan-assembler-times "vfirst.m" 1 } } | { dg-final { scan-assembler-times "vmor.m" 1 } }
