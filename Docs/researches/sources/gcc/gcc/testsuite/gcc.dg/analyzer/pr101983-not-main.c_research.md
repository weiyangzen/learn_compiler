# Research: sources/gcc/gcc/testsuite/gcc.dg/analyzer/pr101983-not-main.c

## Purpose
`sources/gcc/gcc/testsuite/gcc.dg/analyzer/pr101983-not-main.c` is a leak-detection regression built around a heap-allocated linked list. The distinction in this file is whether the analyzer treats the top-level function like a program entry point or an ordinary helper; the current expectations are `leak of 'res', leak of '<unknown>'`.

## Important APIs/Data Structures
Defined entry points/helpers: `void func(struct list **res) {`, `void not_main() {`. Important called APIs/builtins: `free`, `malloc`. Direct includes: `#include <stdbool.h>`, `#include <stddef.h>`, `#include <stdlib.h>`. Named data structures visible in the file: `list`.

## Control Flow
Control-flow shape: if x4, while x1, do x1. Diagnostic anchors are attached directly to the operations that should trigger the analyzer, so execution is meant to reach those statements on the intended path.

## Dependencies
Header dependencies are only what the file includes directly: `#include <stdbool.h>`, `#include <stddef.h>`, `#include <stdlib.h>`. Test-harness dependencies are expressed with dg directives such as `dg-additional-options`, `dg-warning`, `dg-warning`.

## Integration Points
Integration is through the GCC testsuite harness: the source is compiled under the specified options, and the analyzer output is matched against inline dg expectations attached to this reduced example.

## Risks
The main maintenance risk is diagnostic drift: wording, caret locations, path formatting, or event counts may change even if the underlying analyzer behavior stays correct.

## Test/Build Signals
The file has 3 dg directives/expectation lines, including 2 warning matchers, 0 note/path matchers, and 0 bogus guards. Positive build signal: the analyzer should emit the inline warning(s) named in the source.
