# Research: sources/gcc/gcc/testsuite/gcc.dg/sso/dump.h

## Purpose
Force function call.  NVPTX's IO is extremely limited. Provides byte-dump output helpers so scalar_storage_order tests can compare exact in-memory layouts against expected byte sequences.

## Important APIs/Data Structures
Defined functions: dump, put, new_line.

## Control Flow
The file contributes helper logic whose flow is crafted to trigger a specific optimization or code-generation path when another test links or compiles it. The visible shape includes loop constructs (2 for).

## Dependencies
Layout checks depend on byte-oriented dump helpers instead of source-level printing, which keeps storage-order assertions exact.

## Integration Points
Within the provided subset this file is consumed by sources/gcc/gcc/testsuite/gcc.dg/sso/p1.c, sources/gcc/gcc/testsuite/gcc.dg/sso/p13.c, sources/gcc/gcc/testsuite/gcc.dg/sso/p2.c, sources/gcc/gcc/testsuite/gcc.dg/sso/p3.c, sources/gcc/gcc/testsuite/gcc.dg/sso/p4.c, sources/gcc/gcc/testsuite/gcc.dg/sso/p5.c. Integration is through standard DejaGnu compile/link/run expectations attached directly to this source. Because this is a header, its practical integration point is inclusion by sibling tests rather than standalone execution.

## Risks
The key risk is layout drift: a copy, field assignment, or initialization that ignores scalar storage order will change the dumped bytes immediately.

## Test/Build Signals
dg-do expects `unspecified`.
