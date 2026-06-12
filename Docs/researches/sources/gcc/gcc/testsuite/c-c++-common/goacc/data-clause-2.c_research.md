# Research: sources/gcc/gcc/testsuite/c-c++-common/goacc/data-clause-2.c

## Purpose
The file is a focused GCC testsuite case for OpenACC data clause diagnostics for array sections and duplicate mappings. The leading comment frames it as: Test data clause diagnostics. It centers on pragmas such as `#pragma acc parallel copy (p[-1:2])`, `#pragma acc parallel copy (q[-1:2][0:10])`, `#pragma acc parallel copy (q[-1:2][-2:10]) /* { dg-error "negative low bound in array section in" } */`, `#pragma acc parallel copy (r[-1:2])` and related variants.

## Important APIs/Data Structures
OpenACC constructs: `parallel`; Notable clauses: `copy`; Entry points/helpers: `foo`.

## Control Flow
Defines 1 function (`foo`). Exercises OpenACC constructs `parallel` x18. DejaGnu annotations add 14 expected compile-time error assertions.

## Dependencies
Runs under the GCC DejaGnu testsuite and depends on OpenACC front-end parsing/lowering.

## Integration Points
Lives in `gcc/testsuite/c-c++-common/goacc`, so it feeds shared C/C++ OpenACC regression coverage; Cross-references sibling or related tests such as `../../g++.dg/goacc/data-clause-2.C`, `cache`, `cache-3-2.c`, `../gomp/map-2.c`.

## Risks
Parser/semantic diagnostics could drift and either stop rejecting invalid clauses or change wording enough to break expected matches.

## Test/Build Signals
14 errors.
