# Research: sources/gcc/gcc/testsuite/gcc.dg/sso/ipa-sra-1.c

## Purpose
Provides companion layout checks or shared definitions for the scalar_storage_order runtime micro-suite under gcc.dg/sso/.

## Important APIs/Data Structures
Defined functions: fill, readLE, readBE, main. Named aggregates struct __attribute__, struct LE, struct BE. Key compiler/runtime entry points include __builtin_abort. Relevant file-scope state includes struct LE gle; struct BE gbe.

## Control Flow
Execution funnels through `main` and reaches the checked condition through the helper routines or direct expressions in this file. The visible shape includes 2 conditional checks.

## Dependencies
Dependencies are light: the test mostly relies on GCC builtins, extern declarations, and DejaGnu directives.

## Integration Points
Integration is through standard DejaGnu compile/link/run expectations attached directly to this source. It participates in the scalar_storage_order micro-suite, where shared fixtures and byte dumps let multiple files validate one storage-order contract from different angles.

## Risks
The key risk is layout drift: a copy, field assignment, or initialization that ignores scalar storage order will change the dumped bytes immediately.

## Test/Build Signals
dg-do expects `run`. Key options: `-O2 -fipa-sra`.
