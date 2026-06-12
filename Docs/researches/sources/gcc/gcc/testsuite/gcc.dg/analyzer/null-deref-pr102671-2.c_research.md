# Research: sources/gcc/gcc/testsuite/gcc.dg/analyzer/null-deref-pr102671-2.c

## Purpose
`sources/gcc/gcc/testsuite/gcc.dg/analyzer/null-deref-pr102671-2.c` is a null-dereference regression. It encodes a previously problematic access pattern and checks that the analyzer either suppresses a false positive or keeps the control/data-flow sound; the file references `bogus:dereference of NULL 'time'`.

## Important APIs/Data Structures
Defined entry points/helpers: `static struct Lisp_Cons * XCONS (struct lisp *a) {`, `static struct lisp * XCDR (struct lisp *c) {`, `static _Bool TAGGEDP (struct lisp *a, unsigned tag) {`, `static _Bool VECTORLIKEP (struct lisp *x) {`, `static _Bool PSEUDOVECTOR_TYPEP (union vectorlike_header const *a, int code) {`, `static _Bool PSEUDOVECTORP (struct lisp *a, int code) {`. Important called APIs/builtins: `some_function`. Named data structures visible in the file: `lisp`, `Lisp_Symbol`, `Lisp_Cons`.

## Control Flow
Control-flow shape: if x2, return x10. The key path is negative: the source encodes a shape that previously triggered a false positive, and the `dg-bogus` marker asserts that the path should now compile cleanly.

## Dependencies
Test-harness dependencies are expressed with dg directives such as `dg-require-effective-target`, `dg-additional-options`, `dg-bogus`.

## Integration Points
Integration is through the GCC testsuite harness: the source is compiled under the specified options, and the analyzer output is matched against inline dg expectations attached to this reduced example.

## Risks
Because the file carries `dg-bogus` expectations, regressions may reappear as false positives if state merging, purity inference, or target-specific lowering changes.

## Test/Build Signals
The file has 3 dg directives/expectation lines, including 0 warning matchers, 0 note/path matchers, and 1 bogus guards. Negative build signal: diagnostics named by `dg-bogus` must stay absent.
