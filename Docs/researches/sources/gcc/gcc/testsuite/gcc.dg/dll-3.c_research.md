# Research: sources/gcc/gcc/testsuite/gcc.dg/dll-3.c

## Purpose
This file is a GCC `gcc.dg` regression test for Windows DLL import/export code generation. It validates behavior at compile time rather than through a large standalone program.

## Important APIs/Data Structures
- Function `foo1()` is a direct compilation or runtime probe.
- Function `foo2()` is a direct compilation or runtime probe.

## Control Flow
The file defines focused helper routines that are compiled or analyzed directly by the DejaGnu harness. The interesting path ends at final code generation, where the harness inspects assembler text instead of program output.

## Dependencies
- Execution is gated by target predicates, so coverage depends on the active GCC testsuite board and effective-target support.
- Relies on assembler text matching, which ties the test to backend spelling and object-format details.

## Integration Points
- Integrated through the `gcc.dg` DejaGnu harness, which interprets embedded `dg-*` comments as the test contract.
- Final scan directives connect the source to GCC dump files or assembler output produced later in the pipeline.

## Risks
- Diagnostic wording and type pretty-printing are brittle; legitimate message reformatting can break the test without a semantic regression.
- Assembler regexes are backend- and syntax-sensitive, so unrelated codegen cleanup can cause false failures.

## Test/Build Signals
- Harness directives present: `dg-do`, `dg-warning`, `dg-final`.
- Success depends on regex matches against emitted assembler output.
