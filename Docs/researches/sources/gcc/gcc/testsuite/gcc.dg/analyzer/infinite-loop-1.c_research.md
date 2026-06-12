# Research: sources/gcc/gcc/testsuite/gcc.dg/analyzer/infinite-loop-1.c

## Purpose
`sources/gcc/gcc/testsuite/gcc.dg/analyzer/infinite-loop-1.c` is a control-flow termination regression. It encodes loops or recursion that should be classified as non-terminating, or guarded variants that should not, and checks `infinite loop, infinite loop, infinite loop, infinite loop, bogus:infinite loop, bogus:infinite loop`.

## Important APIs/Data Structures
Defined entry points/helpers: `static void __attribute__((noinline)) do_nothing (void) { } void test_empty_while_true () { while (1) {} /* { dg-warning "infinite loop" } */ /* { dg-message "looping back\.\.\." "" { target *-*-* } .-1 } */ /* { dg-message "\.\.\.to here" "" { target *-*-* } .-2 } */ } void test_empty_do_while () {`, `void test_empty_for () {`, `void test_while_true_maybe_useful_work () {`, `void test_while_true_interproc_empty () {`, `void test_while_true_increment_local () {`, `void test_while_true_increment_global () {`. Important called APIs/builtins: `maybe_useful_work`, `do_nothing`, `check_flag`, `test_empty_do_while`, `test_empty_while_true`, `test_field_1`, `test_field_2`, `test_volatile_global`. Named data structures visible in the file: `st`.

## Control Flow
Control-flow shape: if x4, switch x1, for x7, while x24, do x2, return x3. Diagnostic anchors are attached directly to the operations that should trigger the analyzer, so execution is meant to reach those statements on the intended path. The loop body is deliberately non-terminating or hard to summarize, which is the feature under test rather than an accident.

## Dependencies
Test-harness dependencies are expressed with dg directives such as `dg-additional-options`, `dg-warning`, `dg-message`, `dg-message`, `dg-warning`.

## Integration Points
Integration is through the GCC testsuite harness: the source is compiled under the specified options, and the analyzer output is matched against inline dg expectations attached to this reduced example.

## Risks
The main maintenance risk is diagnostic drift: wording, caret locations, path formatting, or event counts may change even if the underlying analyzer behavior stays correct. Because the file carries `dg-bogus` expectations, regressions may reappear as false positives if state merging, purity inference, or target-specific lowering changes.

## Test/Build Signals
The file has 27 dg directives/expectation lines, including 16 warning matchers, 7 note/path matchers, and 3 bogus guards. Positive build signal: the analyzer should emit the inline warning(s) named in the source. Negative build signal: diagnostics named by `dg-bogus` must stay absent.
