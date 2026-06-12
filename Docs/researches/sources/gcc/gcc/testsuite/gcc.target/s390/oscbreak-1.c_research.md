# Research: sources/gcc/gcc/testsuite/gcc.target/s390/oscbreak-1.c

## Purpose
This file is a GCC testsuite compile-and-scan testcase named `oscbreak-1.c` under `sources/gcc/gcc/testsuite/gcc.target/s390`. Its DejaGNU directives make the compiled artifact or runtime result the observable contract. Its main purpose is to lock down scheduler-inserted `osc_break` placement and the conditions under which it should appear. The concrete callable surface in this file is `foo`, `bar`. Scenario-shaping options include `-O1 -mtune=z13 -fschedule-insns -dp`.

## Important APIs/data structures
Defined entry points include `foo`, `bar`.

## Control flow
The source keeps control flow shallow because the final observable result is the generated code or compiler diagnostic, not a rich runtime algorithm. Raw source flow markers include 2 `for` loop(s), 1 `if` condition(s). Named functions participating directly are `foo`, `bar`. After compilation, DejaGNU finishes the control-flow contract by scanning for artifacts such as `osc_break`.

## Dependencies
DejaGNU drives it with mode `compile`. Compiler-option dependencies include `-O1 -mtune=z13 -fschedule-insns -dp`.

## Integration points
The file integrates with the GCC testsuite through embedded DejaGNU directives, so compiler diagnostics, assembler text, tree dumps, and runtime results become the pass/fail interface. Its strongest backend integration point is artifact scanning for `osc_break`, which ties the test directly to S/390 lowering details.

## Risks
The biggest regression risk is brittleness in exact scan strings: legitimate backend cleanups can still break the test if they rename, reorder, or slightly reformatted the expected instructions. Another risk is architecture drift: many expectations are valid only for the specific `-march`, ABI, or optimization level embedded in the file.

## Test/build signals
Mode: `compile`. Compiler options: `-O1 -mtune=z13 -fschedule-insns -dp`. Final checks: `scan-assembler-times "osc_break" 1`. Assembler or dump expectations mention `osc_break`.
