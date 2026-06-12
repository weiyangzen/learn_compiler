# Research: sources/gcc/gcc/testsuite/gcc.target/s390/memset-1.c

## Purpose
This file is a GCC testsuite compile-and-scan testcase named `memset-1.c` under `sources/gcc/gcc/testsuite/gcc.target/s390`. Its DejaGNU directives make the compiled artifact or runtime result the observable contract. The source comment frames it as Make sure that short memset's with constant length are emitted without loop statements. Its main purpose is to lock down string-operation lowering such as `memcpy`, `memset`, or `rawmemchr` pattern recognition. The concrete callable surface in this file is `memset0`, `memset1`, `memset2`, `memset3`, `memset4`, `memset5`, `memset6`, `memset7`, `memset8`, `memset9`, `memset10`, `clrmem0`, and 9 more. Scenario-shaping options include `-O3 -mzarch -march=z13`.

## Important APIs/data structures
Defined entry points include `memset0`, `memset1`, `memset2`, `memset3`, `memset4`, `memset5`, `memset6`, `memset7`, `memset8`, `memset9`, `memset10`, `clrmem0`, `clrmem1`, `clrmem2`, and 7 more. The builtin surface is `__builtin_memset`. GCC attributes participating in semantics include `target`, `tune`, `z10`.

## Control flow
The source keeps control flow shallow because the final observable result is the generated code or compiler diagnostic, not a rich runtime algorithm. Raw source flow markers include 23 `return` site(s). Named functions participating directly are `memset0`, `memset1`, `memset2`, `memset3`, `memset4`, `memset5`, `memset6`, `memset7`, `memset8`, `memset9`, `memset10`, `clrmem0`, `clrmem1`, `clrmem2`, and 7 more. After compilation, DejaGNU finishes the control-flow contract by scanning for artifacts such as `mvi\\s`, `mvc\\s`, `xc\\s`, `stc\\s`, `stcy\\s`, `pfd\\s`, `vst\\s`.

## Dependencies
DejaGNU drives it with mode `compile`. Compiler-option dependencies include `-O3 -mzarch -march=z13`. It also depends on GCC correctly parsing attributes such as `target`, `tune`, `z10`.

## Integration points
The file integrates with the GCC testsuite through embedded DejaGNU directives, so compiler diagnostics, assembler text, tree dumps, and runtime results become the pass/fail interface. Its strongest backend integration point is artifact scanning for `mvi\\s`, `mvc\\s`, `xc\\s`, `stc\\s`, `stcy\\s`, `pfd\\s`, `vst\\s`, which ties the test directly to S/390 lowering details. Builtins such as `__builtin_memset` connect the source directly to front-end builtin expansion and the S/390 backend patterns that lower them. Attribute handling through `target`, `tune`, `z10` is part of the integration surface.

## Risks
The biggest regression risk is brittleness in exact scan strings: legitimate backend cleanups can still break the test if they rename, reorder, or slightly reformatted the expected instructions. Another risk is architecture drift: many expectations are valid only for the specific `-march`, ABI, or optimization level embedded in the file. These cases also guard target-specific expansions that are easy to perturb when generic middle-end optimization or RTL splitting changes the surrounding shape.

## Test/build signals
Mode: `compile`. Compiler options: `-O3 -mzarch -march=z13`. Final checks: `scan-assembler-times "mvi\\s" 1`, `scan-assembler-times "mvc\\s" 19`, `scan-assembler-times "xc\\s" 28`, `scan-assembler-times "stc\\s" 21`, `scan-assembler-times "stcy\\s" 0`, `scan-assembler-times "pfd\\s" 2`, `scan-assembler-times "vst\\s" 3`. Assembler or dump expectations mention `mvi\\s`, `mvc\\s`, `xc\\s`, `stc\\s`, `stcy\\s`, `pfd\\s`, `vst\\s`.
