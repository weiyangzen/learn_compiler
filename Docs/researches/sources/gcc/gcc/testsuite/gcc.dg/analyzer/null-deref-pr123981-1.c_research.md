# Research: sources/gcc/gcc/testsuite/gcc.dg/analyzer/null-deref-pr123981-1.c

## Purpose
`sources/gcc/gcc/testsuite/gcc.dg/analyzer/null-deref-pr123981-1.c` is a null-dereference regression. It encodes a previously problematic access pattern and checks that the analyzer either suppresses a false positive or keeps the control/data-flow sound; the file references `bogus:-Wanalyzer-null-dereference`.

## Important APIs/Data Structures
Defined entry points/helpers: `int main() {`. Important called APIs/builtins: `getgs`, `_writegsbase_u64`. Direct includes: `#include <immintrin.h>`.

## Control Flow
Control-flow shape: do x1, return x1. The key path is negative: the source encodes a shape that previously triggered a false positive, and the `dg-bogus` marker asserts that the path should now compile cleanly.

## Dependencies
Header dependencies are only what the file includes directly: `#include <immintrin.h>`. Test-harness dependencies are expressed with dg directives such as `dg-do`, `dg-additional-options`, `dg-bogus`.

## Integration Points
Integration is through the GCC testsuite harness: the source is compiled under the specified options, and the analyzer output is matched against inline dg expectations attached to this reduced example.

## Risks
Because the file carries `dg-bogus` expectations, regressions may reappear as false positives if state merging, purity inference, or target-specific lowering changes.

## Test/Build Signals
The file has 3 dg directives/expectation lines, including 0 warning matchers, 0 note/path matchers, and 1 bogus guards. Negative build signal: diagnostics named by `dg-bogus` must stay absent.
