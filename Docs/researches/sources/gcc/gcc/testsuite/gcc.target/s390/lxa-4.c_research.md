# Research: sources/gcc/gcc/testsuite/gcc.target/s390/lxa-4.c

## Purpose
This file is a GCC testsuite compile-and-scan testcase named `lxa-4.c` under `sources/gcc/gcc/testsuite/gcc.target/s390`. Its DejaGNU directives make the compiled artifact or runtime result the observable contract. Its main purpose is to lock down indexed address-generation instructions such as `lxa` or `llxa` and their selection boundaries. The concrete callable surface in this file is `lxab`, `lxah`, `lxaf`, `lxag`, `lxaq`. Scenario-shaping options include `-O1 -march=arch15`.

## Important APIs/data structures
Defined entry points include `lxab`, `lxah`, `lxaf`, `lxag`, `lxaq`.

## Control flow
The source keeps control flow shallow because the final observable result is the generated code or compiler diagnostic, not a rich runtime algorithm. Raw source flow markers include 5 `return` site(s). Named functions participating directly are `lxab`, `lxah`, `lxaf`, `lxag`, `lxaq`. After compilation, DejaGNU finishes the control-flow contract by scanning for artifacts such as `\tlxab\t%r[0-9]+,42\(%r[0-9]+,%r[0-9]+\)`, `\tlxah\t%r[0-9]+,42\(%r[0-9]+,%r[0-9]+\)`, `\tlxaf\t%r[0-9]+,42\(%r[0-9]+,%r[0-9]+\)`, `\tlxag\t%r[0-9]+,42\(%r[0-9]+,%r[0-9]+\)`, `\tlxaq\t%r[0-9]+,42\(%r[0-9]+,%r[0-9]+\)`.

## Dependencies
DejaGNU drives it with mode `compile target lp64`. Compiler-option dependencies include `-O1 -march=arch15`.

## Integration points
The file integrates with the GCC testsuite through embedded DejaGNU directives, so compiler diagnostics, assembler text, tree dumps, and runtime results become the pass/fail interface. Its strongest backend integration point is artifact scanning for `\tlxab\t%r[0-9]+,42\(%r[0-9]+,%r[0-9]+\)`, `\tlxah\t%r[0-9]+,42\(%r[0-9]+,%r[0-9]+\)`, `\tlxaf\t%r[0-9]+,42\(%r[0-9]+,%r[0-9]+\)`, `\tlxag\t%r[0-9]+,42\(%r[0-9]+,%r[0-9]+\)`, `\tlxaq\t%r[0-9]+,42\(%r[0-9]+,%r[0-9]+\)`, which ties the test directly to S/390 lowering details.

## Risks
The biggest regression risk is brittleness in exact scan strings: legitimate backend cleanups can still break the test if they rename, reorder, or slightly reformatted the expected instructions. Another risk is architecture drift: many expectations are valid only for the specific `-march`, ABI, or optimization level embedded in the file.

## Test/build signals
Mode: `compile target lp64`. Compiler options: `-O1 -march=arch15`. Final checks: `scan-assembler \tlxab\t%r[0-9]+,42\(%r[0-9]+,%r[0-9]+\)`, `scan-assembler \tlxah\t%r[0-9]+,42\(%r[0-9]+,%r[0-9]+\)`, `scan-assembler \tlxaf\t%r[0-9]+,42\(%r[0-9]+,%r[0-9]+\)`, `scan-assembler \tlxag\t%r[0-9]+,42\(%r[0-9]+,%r[0-9]+\)`, `scan-assembler \tlxaq\t%r[0-9]+,42\(%r[0-9]+,%r[0-9]+\)`. Assembler or dump expectations mention `\tlxab\t%r[0-9]+,42\(%r[0-9]+,%r[0-9]+\)`, `\tlxah\t%r[0-9]+,42\(%r[0-9]+,%r[0-9]+\)`, `\tlxaf\t%r[0-9]+,42\(%r[0-9]+,%r[0-9]+\)`, `\tlxag\t%r[0-9]+,42\(%r[0-9]+,%r[0-9]+\)`, `\tlxaq\t%r[0-9]+,42\(%r[0-9]+,%r[0-9]+\)`.
