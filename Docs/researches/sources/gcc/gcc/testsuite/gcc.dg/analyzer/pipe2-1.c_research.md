# Research: sources/gcc/gcc/testsuite/gcc.dg/analyzer/pipe2-1.c

## Purpose
`sources/gcc/gcc/testsuite/gcc.dg/analyzer/pipe2-1.c` is the `pipe2` analogue of the pipe descriptor-state tests. It checks leak reporting and failure-path uninitialized use via `leak of file descriptor 'fds\\\[0\\\]', leak of file descriptor 'fds\\\[1\\\]', CONJURED, CONJURED`.

## Important APIs/Data Structures
Defined entry points/helpers: `void test_leak (void) {`, `void test_close (void) {`, `void test_unchecked (void) {`. Important called APIs/builtins: `close`, `pipe2`, `__analyzer_describe`. Direct includes: `#include "analyzer-decls.h"`.

## Control Flow
Control-flow shape: if x2, return x2. Diagnostic anchors are attached directly to the operations that should trigger the analyzer, so execution is meant to reach those statements on the intended path.

## Dependencies
Header dependencies are only what the file includes directly: `#include "analyzer-decls.h"`. Test-harness dependencies are expressed with dg directives such as `dg-additional-options`, `dg-message`, `dg-message`, `dg-line`, `dg-warning`.

## Integration Points
Integration is through analyzer-specific builtin hooks from `analyzer-decls.h` and the corresponding state-machine or summary logic in the analyzer.

## Risks
The main maintenance risk is diagnostic drift: wording, caret locations, path formatting, or event counts may change even if the underlying analyzer behavior stays correct.

## Test/Build Signals
The file has 13 dg directives/expectation lines, including 6 warning matchers, 5 note/path matchers, and 0 bogus guards. Positive build signal: the analyzer should emit the inline warning(s) named in the source.
