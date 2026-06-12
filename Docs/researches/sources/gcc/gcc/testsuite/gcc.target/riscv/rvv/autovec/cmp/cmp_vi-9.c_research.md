# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/cmp/cmp_vi-9.c

## Purpose
This is a compile-focused RVV autovectorization test for compare-against-immediate loops. It feeds a specific loop idiom to GCC under RISC-V vector options and uses scan directives on assembler or tree dumps to confirm the intended lowering path.

## Important APIs/Data Structures
Primary scalar types covered: char, int, unsigned char.

## Control Flow
Most executable structure is implicit, either because the file is mostly directives or because included templates provide the loop bodies. There is no standalone runtime driver here; the file succeeds by compiling to the expected internal form or machine instructions.

## Dependencies
Includes: macro.h. Relevant DejaGnu options: { dg-options "-march=rv64gcv -mabi=lp64d -O3" }

## Integration Points
It integrates as a compile-only GCC testsuite case whose external contract is the emitted RVV opcode mix or optimized dump markers.

## Risks
The test is coupled to a specific optimization shape, so backend cleanup or naming changes can break it even when user-visible semantics remain correct.

## Test/Build Signals
DejaGnu directives: { dg-do compile }; { dg-options "-march=rv64gcv -mabi=lp64d -O3" }; { dg-final { scan-assembler-times {vmsle\.vi} 7 { target {; { dg-final { scan-assembler-times {vmsleu\.vi} 9 { target { Key build/test checks: { dg-final { scan-assembler-times {vmsle\.vi} 7 { target { | { dg-final { scan-assembler-times {vmsleu\.vi} 9 { target { | { dg-final { scan-assembler-times {vmsle\.vi} 4 { target { | { dg-final { scan-assembler-times {vmsleu\.vi} 6 { target { | { dg-final { scan-assembler-times {vmsle\.vi} 3 { target { | { dg-final { scan-assembler-times {vmsleu\.vi} 5 { target {
