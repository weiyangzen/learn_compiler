# Research: sources/gcc/gcc/testsuite/gcc.dg/plugin/infoleak-uninit-size-1.c

## Purpose
This file is an ICE-regression test for the analyzer when the size argument to `copy_to_user` is itself uninitialized and the usual uninitialized-value warning is disabled. The goal is to ensure the compiler remains stable even when it cannot or should not emit the primary uninitialized-value diagnostic.

## Important APIs/Data Structures
The only relevant API is `copy_to_user(void* to, void* from, unsigned long n)`. `n` is the intentionally uninitialized size variable, and `buf[16]` is dead local storage included to resemble the original reduced kernel pattern.

## Control Flow
`test_uninit_size` declares `n` without initialization and immediately passes it as the length argument to `copy_to_user`. Because `-Wno-analyzer-use-of-uninitialized-value` is enabled, the test is about non-crashing compilation rather than about a specific emitted warning.

## Dependencies
The file depends solely on the analyzer frontend and the external declaration of `copy_to_user`. There are no helper headers beyond the compile options.

## Integration Points
This integrates with the analyzer testsuite through `dg-options "-fanalyzer -Wno-analyzer-use-of-uninitialized-value"`. Its purpose is resilience testing of diagnostic generation, not a plugin callback or pass.

## Risks
Since the file does not pin a specific diagnostic, silent behavior changes are harder to notice unless they reintroduce a crash. The dead `buf` local also means optimizations could reshape the reduced reproducer, though the test is compile-only.

## Test/Build Signals
Success is simply that the file compiles under `-fanalyzer` without an internal compiler error. No warning is required because the uninitialized-value diagnostic is explicitly disabled.

