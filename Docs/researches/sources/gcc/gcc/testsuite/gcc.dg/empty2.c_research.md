# Research: sources/gcc/gcc/testsuite/gcc.dg/empty2.c

## Purpose
This file is a GCC `gcc.dg` regression test for empty source/header handling. It validates behavior at compile time rather than through a large standalone program.

## Important APIs/Data Structures
- Named type `struct A` is part of the test surface.
- Named type `struct has` is part of the test surface.
- Function `foo()` is a direct compilation or runtime probe.
- Function `bar()` is a direct compilation or runtime probe.

## Control Flow
The file defines focused helper routines that are compiled or analyzed directly by the DejaGnu harness. Compilation is expected to surface specific diagnostics at marked source locations, so control flow is secondary to token placement.

## Dependencies
- Depends primarily on the DejaGnu `gcc.dg` harness and the compiler front end handling this translation unit.

## Integration Points
- Integrated through the `gcc.dg` DejaGnu harness, which interprets embedded `dg-*` comments as the test contract.

## Risks
- Diagnostic wording and type pretty-printing are brittle; legitimate message reformatting can break the test without a semantic regression.
- Minimal source files can fail for harness reasons that are harder to diagnose because they provide little in-file context.

## Test/Build Signals
- Harness directives present: `dg-do`, `dg-options`, `dg-warning`.
- Key option lines: `/* { dg-options "-pedantic" } */`.
