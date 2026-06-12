# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rv32i_zcmp.c

## Purpose
Exercises compact prologue/epilogue generation or RV32E-specific calling-convention details under compressed push/pop support.

## Important APIs/Data Structures
Key symbols: test1, test3, callPrintInts, callPrint, foo.
Assembly body anchors are named for: test1, test2_step1_0_size, test3, outgoing_stack_args, callPrintInts, callPrint, callPrint_S, callPrint_2.

## Control Flow
named comments define exact assembly body expectations that `check-function-bodies` matches; primary entry points in this file are test1, test3, callPrintInts, callPrint, foo.

## Dependencies
- DejaGnu directives: dg-do compile; dg-options " -Os -march=rv32imaf_zca_zcmp -mabi=ilp32f -mcmodel=medlow".
- externally provided functions/types referenced from this TU: my_getchar, getf, __attribute__, getint, PrintInts, PrintInts2, f1, f2.

## Integration Points
- integrates with the testsuite assembly body matcher rather than only counting mnemonics.

## Risks
- whole-function regex matching is sensitive to prologue, register-allocation, and shrink-wrapping changes.

## Test/Build Signals
- mode/options: dg-do compile | dg-options " -Os -march=rv32imaf_zca_zcmp -mabi=ilp32f -mcmodel=medlow"
- validation directives: { dg-final { check-function-bodies "**" "" } }
