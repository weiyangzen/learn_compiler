# Research: sources/gcc/gcc/testsuite/gm2/cpp/fail/another.h

## Purpose
Supplies a preprocessor input used by the GNU Modula-2 cpp-related testcase `another.h`. It is part of the negative or preprocessing-only surface rather than a standalone program.

## Important APIs/Data Structures
Headers: "bother.h".

## Control Flow
There is no runtime control flow in the header itself; it influences compilation by injecting macros, typedefs, or prototypes into includers.

## Dependencies
The source depends on GNU Modula-2 harness code that imports or links it. Direct includes: "bother.h". Testsuite mode inferred from path: `fail`.

## Integration Points
This native file integrates at the language boundary, supplying symbols or headers that GM2-generated code consumes during compile, link, or runtime exception tests.

## Risks
Many GM2 files are interface-only, so they verify contract shape more than deep runtime behavior. Negative tests are sensitive to exact parser or semantic diagnostics and can become brittle if error wording or recovery strategy changes.

## Test/Build Signals
Testsuite mode inferred from path: `fail`. Validation comes from compilation success, runtime exit status, or explicit scan directives in the surrounding testsuite entry.
