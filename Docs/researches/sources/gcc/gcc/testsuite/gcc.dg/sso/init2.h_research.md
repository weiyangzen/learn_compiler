# Research: sources/gcc/gcc/testsuite/gcc.dg/sso/init2.h

## Purpose
Defines scalar_storage_order-annotated aggregates and canonical initialized objects that neighboring runtime tests copy, mutate, and byte-dump.

## Important APIs/Data Structures
Named aggregates struct __attribute__, struct R1, struct R2. Relevant file-scope state includes struct R1 My_R1 = { 2, 0x12345678, 1, 0xAB, 0xCD, 0xEF, 1 }; struct R2 My_R2 = { 2, 0x12345678, 1, 0xAB, 0xCD, 0xEF, 1 }.

## Control Flow
The source is structurally small; the interesting behavior is encoded more in the declarations and expected diagnostics than in local control flow.

## Dependencies
Dependencies are light: the test mostly relies on GCC builtins, extern declarations, and DejaGnu directives.

## Integration Points
Within the provided subset this file is consumed by sources/gcc/gcc/testsuite/gcc.dg/sso/p2.c, sources/gcc/gcc/testsuite/gcc.dg/sso/q2.c, sources/gcc/gcc/testsuite/gcc.dg/sso/t2.c. Integration is through standard DejaGnu compile/link/run expectations attached directly to this source. Because this is a header, its practical integration point is inclusion by sibling tests rather than standalone execution.

## Risks
The key risk is layout drift: a copy, field assignment, or initialization that ignores scalar storage order will change the dumped bytes immediately.

## Test/Build Signals
dg-do expects `unspecified`.
