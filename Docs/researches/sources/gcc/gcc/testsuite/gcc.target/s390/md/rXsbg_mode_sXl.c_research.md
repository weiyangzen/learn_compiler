# Research: sources/gcc/gcc/testsuite/gcc.target/s390/md/rXsbg_mode_sXl.c

## Purpose
This file is a GCC testsuite runtime-and-scan testcase named `rXsbg_mode_sXl.c` under `sources/gcc/gcc/testsuite/gcc.target/s390/md`. Its DejaGNU directives make the compiled artifact or runtime result the observable contract. The source comment frames it as Machine description pattern tests. Its main purpose is to lock down rotation, shift, and mask folding handled by the `rXsbg` instruction family. The concrete callable surface in this file is `si_sll`, `si_srl`, `rosbg_si_sll`, `rosbg_si_srl`, `rxsbg_si_sll`, `rxsbg_si_srl`, `di_sll`, `di_srl`, `rosbg_di_sll`, `rosbg_di_srl`, `rxsbg_di_sll`, `rxsbg_di_srl`, and 1 more. Scenario-shaping options include `-mzarch -save-temps`.

## Important APIs/data structures
Defined entry points include `si_sll`, `si_srl`, `rosbg_si_sll`, `rosbg_si_srl`, `rxsbg_si_sll`, `rxsbg_si_srl`, `di_sll`, `di_srl`, `rosbg_di_sll`, `rosbg_di_srl`, `rxsbg_di_sll`, `rxsbg_di_srl`, `main`. File-scope objects or declarations include `b`. The builtin surface is `__builtin_abort`. GCC attributes participating in semantics include `noinline`.

## Control flow
The file usually drives one or more helper functions from `main`, then uses `assert`, `__builtin_abort`, or a returned status code to turn backend behavior into a runtime pass/fail result. Raw source flow markers include 8 `if` condition(s), 13 `return` site(s). Named functions participating directly are `si_sll`, `si_srl`, `rosbg_si_sll`, `rosbg_si_srl`, `rxsbg_si_sll`, `rxsbg_si_srl`, `di_sll`, `di_srl`, `rosbg_di_sll`, `rosbg_di_srl`, `rxsbg_di_sll`, `rxsbg_di_srl`, `main`. After compilation, DejaGNU finishes the control-flow contract by scanning for artifacts such as `rosbg\t%r.,%r.,32,62,1`, `rosbg\t%r.,%r.,34,63,62`, `rxsbg\t%r.,%r.,32,62,1`, `rxsbg\t%r.,%r.,34,63,62`, `rosbg\t%r.,%r.,0,62,1`, `rosbg\t%r.,%r.,2,63,62`, `rxsbg\t%r.,%r.,0,62,1`, `rxsbg\t%r.,%r.,2,63,62`.

## Dependencies
DejaGNU drives it with mode `assemble`, `run target s390_useable_hw`. Compiler-option dependencies include `-mzarch -save-temps`. Conditional skip or XFAIL filters include `"" *-*-* "-march=z9*" "-O0" ""`, `"" *-*-* "*" "-O*"`, `"" *-*-* "*" "-march=*"`. It also depends on GCC correctly parsing attributes such as `noinline`.

## Integration points
The file integrates with the GCC testsuite through embedded DejaGNU directives, so compiler diagnostics, assembler text, tree dumps, and runtime results become the pass/fail interface. Its strongest backend integration point is artifact scanning for `rosbg\t%r.,%r.,32,62,1`, `rosbg\t%r.,%r.,34,63,62`, `rxsbg\t%r.,%r.,32,62,1`, `rxsbg\t%r.,%r.,34,63,62`, `rosbg\t%r.,%r.,0,62,1`, `rosbg\t%r.,%r.,2,63,62`, `rxsbg\t%r.,%r.,0,62,1`, `rxsbg\t%r.,%r.,2,63,62`, which ties the test directly to S/390 lowering details. Builtins such as `__builtin_abort` connect the source directly to front-end builtin expansion and the S/390 backend patterns that lower them. Attribute handling through `noinline` is part of the integration surface. The machine-description cases are effectively contracts for named backend patterns, so even small RTL splitting changes can affect them.

## Risks
The biggest regression risk is brittleness in exact scan strings: legitimate backend cleanups can still break the test if they rename, reorder, or slightly reformatted the expected instructions. Another risk is architecture drift: many expectations are valid only for the specific `-march`, ABI, or optimization level embedded in the file.

## Test/build signals
Mode: `assemble`, `run target s390_useable_hw`. Compiler options: `-mzarch -save-temps`. Final checks: `scan-assembler-times "rosbg\t%r.,%r.,32,62,1" 1`, `scan-assembler-times "rosbg\t%r.,%r.,34,63,62" 1`, `scan-assembler-times "rxsbg\t%r.,%r.,32,62,1" 1`, `scan-assembler-times "rxsbg\t%r.,%r.,34,63,62" 1`, `scan-assembler-times "rosbg\t%r.,%r.,0,62,1" 1`, `scan-assembler-times "rosbg\t%r.,%r.,2,63,62" 1`, `scan-assembler-times "rxsbg\t%r.,%r.,0,62,1" 1`, `scan-assembler-times "rxsbg\t%r.,%r.,2,63,62" 1`. Assembler or dump expectations mention `rosbg\t%r.,%r.,32,62,1`, `rosbg\t%r.,%r.,34,63,62`, `rxsbg\t%r.,%r.,32,62,1`, `rxsbg\t%r.,%r.,34,63,62`, `rosbg\t%r.,%r.,0,62,1`, `rosbg\t%r.,%r.,2,63,62`, `rxsbg\t%r.,%r.,0,62,1`, `rxsbg\t%r.,%r.,2,63,62`.
