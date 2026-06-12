# Research: sources/gcc/gcc/testsuite/gcc.target/s390/stack-clash-1.c

## Purpose
This file is a GCC testsuite compile-and-scan testcase named `stack-clash-1.c` under `sources/gcc/gcc/testsuite/gcc.target/s390`. Its DejaGNU directives make the compiled artifact or runtime result the observable contract. The source comment frames it as Make sure a stack probe is emitted also for the remaining bytes after the loop probing the large chunk. Its main purpose is to lock down stack-clash probing sequences for large or unusual stack adjustments. The concrete callable surface in this file is `large_stack`. Scenario-shaping options include `-O2 -march=z9-ec -fstack-clash-protection`.

## Important APIs/data structures
Defined entry points include `large_stack`.

## Control flow
The source keeps control flow shallow because the final observable result is the generated code or compiler diagnostic, not a rich runtime algorithm. Raw source flow markers include 1 `for` loop(s). Named functions participating directly are `large_stack`. After compilation, DejaGNU finishes the control-flow contract by scanning for artifacts such as `cg\t`, `c\t`.

## Dependencies
DejaGNU drives it with mode `compile`. Compiler-option dependencies include `-O2 -march=z9-ec -fstack-clash-protection`.

## Integration points
The file integrates with the GCC testsuite through embedded DejaGNU directives, so compiler diagnostics, assembler text, tree dumps, and runtime results become the pass/fail interface. Its strongest backend integration point is artifact scanning for `cg\t`, `c\t`, which ties the test directly to S/390 lowering details.

## Risks
The biggest regression risk is brittleness in exact scan strings: legitimate backend cleanups can still break the test if they rename, reorder, or slightly reformatted the expected instructions. Another risk is architecture drift: many expectations are valid only for the specific `-march`, ABI, or optimization level embedded in the file. These cases also guard target-specific expansions that are easy to perturb when generic middle-end optimization or RTL splitting changes the surrounding shape.

## Test/build signals
Mode: `compile`. Compiler options: `-O2 -march=z9-ec -fstack-clash-protection`. Final checks: `scan-assembler-times "cg\t" 2 target s390_zarch`, `scan-assembler-times "c\t" 2 target ! s390_zarch`. Assembler or dump expectations mention `cg\t`, `c\t`.
