# Research: sources/gcc/gcc/testsuite/gcc.dg/analyzer/malloc-vs-local-4.c

## Purpose
`sources/gcc/gcc/testsuite/gcc.dg/analyzer/malloc-vs-local-4.c` is a GCC analyzer regression focused on heap state tracking. It drives allocation, free, leak, NULL-result, or realloc-style scenarios and anchors the expected outcome with `dereference of possibly-NULL 'ptr', double-'free' of 'ptr'`.

## Important APIs/Data Structures
Defined entry points/helpers: `void __attribute__((noinline)) callee_1 (int *ptr) {`, `int test_1 (int i, int flag) {`, `void __attribute__((noinline)) callee_2 (int *ptr) {`, `void test_2 (int flag) {`. Important called APIs/builtins: `callee_2`, `free`, `callee_1`, `malloc`. Direct includes: `#include <stdlib.h>`.

## Control Flow
Control-flow shape: if x4, return x1. Diagnostic anchors are attached directly to the operations that should trigger the analyzer, so execution is meant to reach those statements on the intended path.

## Dependencies
Header dependencies are only what the file includes directly: `#include <stdlib.h>`. Test-harness dependencies are expressed with dg directives such as `dg-warning`, `dg-warning`.

## Integration Points
Integration is through the GCC testsuite harness: the source is compiled under the specified options, and the analyzer output is matched against inline dg expectations attached to this reduced example.

## Risks
The main maintenance risk is diagnostic drift: wording, caret locations, path formatting, or event counts may change even if the underlying analyzer behavior stays correct.

## Test/Build Signals
The file has 2 dg directives/expectation lines, including 2 warning matchers, 0 note/path matchers, and 0 bogus guards. Positive build signal: the analyzer should emit the inline warning(s) named in the source.
