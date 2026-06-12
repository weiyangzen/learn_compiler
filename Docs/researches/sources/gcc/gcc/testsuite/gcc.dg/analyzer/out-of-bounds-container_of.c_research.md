# Research: sources/gcc/gcc/testsuite/gcc.dg/analyzer/out-of-bounds-container_of.c

## Purpose
`sources/gcc/gcc/testsuite/gcc.dg/analyzer/out-of-bounds-container_of.c` is an analyzer bounds-check regression. It constructs a concrete overflow, under-read, or zero-sized-region case and verifies the emitted warning and path notes, specifically `stack-based buffer under-read, stack-based buffer under-read`.

## Important APIs/Data Structures
Defined entry points/helpers: `int test (struct outer *outer_p, struct inner *inner_p) {`. Important called APIs/builtins: `container_of`, `__builtin_offsetof`. Named data structures visible in the file: `inner`, `outer`.

## Control Flow
Control-flow shape: do x1, return x2. Diagnostic anchors are attached directly to the operations that should trigger the analyzer, so execution is meant to reach those statements on the intended path.

## Dependencies
Test-harness dependencies are expressed with dg directives such as `dg-line`, `dg-line`, `dg-warning`, `dg-message`, `dg-warning`.

## Integration Points
Integration is through the GCC testsuite harness: the source is compiled under the specified options, and the analyzer output is matched against inline dg expectations attached to this reduced example.

## Risks
The main maintenance risk is diagnostic drift: wording, caret locations, path formatting, or event counts may change even if the underlying analyzer behavior stays correct.

## Test/Build Signals
The file has 6 dg directives/expectation lines, including 2 warning matchers, 2 note/path matchers, and 0 bogus guards. Positive build signal: the analyzer should emit the inline warning(s) named in the source.
