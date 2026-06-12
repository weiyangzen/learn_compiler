# Research: sources/gcc/gcc/testsuite/gcc.dg/analyzer/malloc-ipa-8-lto-c.c

## Purpose
`sources/gcc/gcc/testsuite/gcc.dg/analyzer/malloc-ipa-8-lto-c.c` is a GCC analyzer regression focused on heap state tracking. It drives allocation, free, leak, NULL-result, or realloc-style scenarios and anchors the expected outcome with `double-free`.

## Important APIs/Data Structures
Defined entry points/helpers: `void test (int i) {`, `int main() {`. Important called APIs/builtins: `free`, `free_boxed_int`, `make_boxed_int`. Direct includes: `#include <stdlib.h>`, `#include "malloc-ipa-8-lto.h"`.

## Control Flow
Control-flow shape: do x1, return x1. Diagnostic anchors are attached directly to the operations that should trigger the analyzer, so execution is meant to reach those statements on the intended path.

## Dependencies
Header dependencies are only what the file includes directly: `#include <stdlib.h>`, `#include "malloc-ipa-8-lto.h"`. Local companion sources/headers referenced by name: `sources/gcc/gcc/testsuite/gcc.dg/analyzer/malloc-ipa-8-lto-a.c`, `sources/gcc/gcc/testsuite/gcc.dg/analyzer/malloc-ipa-8-lto-b.c`, `sources/gcc/gcc/testsuite/gcc.dg/analyzer/malloc-ipa-8-lto.h`. Test-harness dependencies are expressed with dg directives such as `dg-do`, `dg-require-effective-target`, `dg-additional-options`, `dg-additional-sources`, `dg-warning`.

## Integration Points
This source is one part of a multi-translation-unit LTO regression. Its integration point is the symbol boundary between helper allocation/free routines and the final caller linked under `-flto`.

## Risks
The main maintenance risk is diagnostic drift: wording, caret locations, path formatting, or event counts may change even if the underlying analyzer behavior stays correct. Cross-TU/LTO cases are sensitive to toolchain configuration and can fail for linkage/setup reasons unrelated to analyzer logic.

## Test/Build Signals
The file has 5 dg directives/expectation lines, including 1 warning matchers, 0 note/path matchers, and 0 bogus guards. Positive build signal: the analyzer should emit the inline warning(s) named in the source. This is a link-stage test, so success requires the extra source set and `-flto`/link directives to work together.
