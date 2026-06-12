# Research: sources/gcc/gcc/testsuite/gcc.target/s390/mfentry-m64-pic.c

## Purpose
This file is a GCC testsuite compile-and-scan testcase named `mfentry-m64-pic.c` under `sources/gcc/gcc/testsuite/gcc.target/s390`. Its DejaGNU directives make the compiled artifact or runtime result the observable contract. Its main purpose is to lock down function-entry instrumentation switches such as `mcount`, `fentry`, and related profile hooks. The concrete callable surface in this file is `profileme`. Scenario-shaping options include `-pg -mfentry -fPIC`.

## Important APIs/data structures
Defined entry points include `profileme`.

## Control flow
The source keeps control flow shallow because the final observable result is the generated code or compiler diagnostic, not a rich runtime algorithm. Named functions participating directly are `profileme`. After compilation, DejaGNU finishes the control-flow contract by scanning for artifacts such as `brasl\t0,__fentry__@PLT\n`.

## Dependencies
DejaGNU drives it with mode `compile target lp64`. Compiler-option dependencies include `-pg -mfentry -fPIC`.

## Integration points
The file integrates with the GCC testsuite through embedded DejaGNU directives, so compiler diagnostics, assembler text, tree dumps, and runtime results become the pass/fail interface. Its strongest backend integration point is artifact scanning for `brasl\t0,__fentry__@PLT\n`, which ties the test directly to S/390 lowering details.

## Risks
The biggest regression risk is brittleness in exact scan strings: legitimate backend cleanups can still break the test if they rename, reorder, or slightly reformatted the expected instructions. Another risk is architecture drift: many expectations are valid only for the specific `-march`, ABI, or optimization level embedded in the file.

## Test/build signals
Mode: `compile target lp64`. Compiler options: `-pg -mfentry -fPIC`. Final checks: `scan-assembler "brasl\t0,__fentry__@PLT\n"`. Assembler or dump expectations mention `brasl\t0,__fentry__@PLT\n`.
