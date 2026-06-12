# Research: sources/gcc/gcc/testsuite/gcc.target/s390/litpool-r3-1.c

## Purpose
This file is a GCC testsuite compile-and-scan testcase named `litpool-r3-1.c` under `sources/gcc/gcc/testsuite/gcc.target/s390`. Its DejaGNU directives make the compiled artifact or runtime result the observable contract. The source comment frames it as Validate that r3 may be used as the literal pool pointer. Test that only on 64-bit for z900 to simplify the test. It's not really different on 31-bit or other cpus. Its main purpose is to lock down literal-pool placement and addressing constraints for immediate materialization. The concrete callable surface in this file is `foo`. Scenario-shaping options include `-march=z900 -O2`.

## Important APIs/data structures
Defined entry points include `foo`. File-scope objects or declarations include `gi`, `x12345678u`.

## Control flow
The source keeps control flow shallow because the final observable result is the generated code or compiler diagnostic, not a rich runtime algorithm. Raw source flow markers include 1 `return` site(s). Named functions participating directly are `foo`. After compilation, DejaGNU finishes the control-flow contract by scanning for artifacts such as `\tlarl\t%r3,.L\[0-9\]`.

## Dependencies
DejaGNU drives it with mode `compile target lp64`. Compiler-option dependencies include `-march=z900 -O2`.

## Integration points
The file integrates with the GCC testsuite through embedded DejaGNU directives, so compiler diagnostics, assembler text, tree dumps, and runtime results become the pass/fail interface. Its strongest backend integration point is artifact scanning for `\tlarl\t%r3,.L\[0-9\]`, which ties the test directly to S/390 lowering details.

## Risks
The biggest regression risk is brittleness in exact scan strings: legitimate backend cleanups can still break the test if they rename, reorder, or slightly reformatted the expected instructions. Another risk is architecture drift: many expectations are valid only for the specific `-march`, ABI, or optimization level embedded in the file.

## Test/build signals
Mode: `compile target lp64`. Compiler options: `-march=z900 -O2`. Final checks: `scan-assembler-times "\tlarl\t%r3,.L\[0-9\]" 1`. Assembler or dump expectations mention `\tlarl\t%r3,.L\[0-9\]`.
