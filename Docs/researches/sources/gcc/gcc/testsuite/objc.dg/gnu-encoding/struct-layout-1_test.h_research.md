# Research: sources/gcc/gcc/testsuite/objc.dg/gnu-encoding/struct-layout-1_test.h

## Purpose
This macro header turns the massive type catalog in `struct-layout-1.h` into one concrete `sizeof` check per generated case. It is the smallest executable bridge between generated declarations and the runtime encoding helpers.

## Important APIs/data structures
Important macros/constants: `TX`.

## Control flow
The `TX` macro expands one generated struct plus one `testN` function. Each expansion compares `objc_sizeof_type(@encoding(...))` with the native `sizeof` result and bumps `fails` on divergence.

## Dependencies
Local headers: `struct-layout-1.h`.

## Integration points
The file feeds the GNU Objective-C encoding regression suite, either as a generator input, a runtime helper, or a common support header for generated tests.

## Risks
Key risks are macro-heavy compatibility code is sensitive to header-order and target-macro differences.

## Test/build signals
As a header, it is validated indirectly by the tests that include it.
