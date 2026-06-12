# Research: sources/gcc/gcc/testsuite/gcc.target/s390/llxa-3.c

## Purpose
This file is a GCC testsuite compile-and-scan testcase named `llxa-3.c` under `sources/gcc/gcc/testsuite/gcc.target/s390`. Its DejaGNU directives make the compiled artifact or runtime result the observable contract. Its main purpose is to lock down indexed address-generation instructions such as `lxa` or `llxa` and their selection boundaries. The concrete callable surface in this file is `llxab`, `llxah`, `llxaf`, `llxag`, `llxaq`. Scenario-shaping options include `-O1 -march=arch15`.

## Important APIs/data structures
Defined entry points include `llxab`, `llxah`, `llxaf`, `llxag`, `llxaq`.

## Control flow
The source keeps control flow shallow because the final observable result is the generated code or compiler diagnostic, not a rich runtime algorithm. Raw source flow markers include 5 `return` site(s). Named functions participating directly are `llxab`, `llxah`, `llxaf`, `llxag`, `llxaq`. After compilation, DejaGNU finishes the control-flow contract by scanning for artifacts such as `\tllxah\t%r[0-9]+,42\(%r[0-9]+,%r[0-9]+\)`, `\tllxaf\t%r[0-9]+,42\(%r[0-9]+,%r[0-9]+\)`, `\tllxag\t%r[0-9]+,42\(%r[0-9]+,%r[0-9]+\)`, `\tllxaq\t%r[0-9]+,42\(%r[0-9]+,%r[0-9]+\)`.

## Dependencies
DejaGNU drives it with mode `compile target lp64`. Compiler-option dependencies include `-O1 -march=arch15`.

## Integration points
The file integrates with the GCC testsuite through embedded DejaGNU directives, so compiler diagnostics, assembler text, tree dumps, and runtime results become the pass/fail interface. Its strongest backend integration point is artifact scanning for `\tllxah\t%r[0-9]+,42\(%r[0-9]+,%r[0-9]+\)`, `\tllxaf\t%r[0-9]+,42\(%r[0-9]+,%r[0-9]+\)`, `\tllxag\t%r[0-9]+,42\(%r[0-9]+,%r[0-9]+\)`, `\tllxaq\t%r[0-9]+,42\(%r[0-9]+,%r[0-9]+\)`, which ties the test directly to S/390 lowering details.

## Risks
The biggest regression risk is brittleness in exact scan strings: legitimate backend cleanups can still break the test if they rename, reorder, or slightly reformatted the expected instructions. Another risk is architecture drift: many expectations are valid only for the specific `-march`, ABI, or optimization level embedded in the file.

## Test/build signals
Mode: `compile target lp64`. Compiler options: `-O1 -march=arch15`. Final checks: `scan-assembler \tllxah\t%r[0-9]+,42\(%r[0-9]+,%r[0-9]+\)`, `scan-assembler \tllxaf\t%r[0-9]+,42\(%r[0-9]+,%r[0-9]+\)`, `scan-assembler \tllxag\t%r[0-9]+,42\(%r[0-9]+,%r[0-9]+\)`, `scan-assembler \tllxaq\t%r[0-9]+,42\(%r[0-9]+,%r[0-9]+\)`. Assembler or dump expectations mention `\tllxah\t%r[0-9]+,42\(%r[0-9]+,%r[0-9]+\)`, `\tllxaf\t%r[0-9]+,42\(%r[0-9]+,%r[0-9]+\)`, `\tllxag\t%r[0-9]+,42\(%r[0-9]+,%r[0-9]+\)`, `\tllxaq\t%r[0-9]+,42\(%r[0-9]+,%r[0-9]+\)`.
