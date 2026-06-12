# Research: sources/gcc/gcc/testsuite/gcc.dg/cpp/c99-hexfloat-3.c

## Purpose
Test for hex floating point constants: in C99 only. Compiler test. Origin: Michael Matz <matz@suse.de>.

## Important APIs/Data Structures
- The main observable API is the DejaGnu directive set embedded in comments plus raw preprocessing tokens in this .c translation unit.

## Control Flow
- The test harness drives the file in `compile` mode, so success is determined at the preprocessing/compilation/runtime stage selected by `dg-do`.
- Expected diagnostics are asserted inline, coupling control flow to exact parser/preprocessor branches that emit bogus=1.

## Dependencies
- Primary external dependency: GCC DejaGnu comment directives such as `dg-do`, `dg-options`, and diagnostic matchers parsed by the testsuite harness.
- Language mode and flags requested here: -std=iso9899:1999 -pedantic-errors.

## Integration Points
- This artifact integrates into `gcc.dg/cpp` as a narrow regression test for libcpp behavior rather than general front-end semantics; the source path itself determines where the harness runs it.

## Risks
- The test is brittle with respect to diagnostic wording and category boundaries because it matches inline messages such as bogus: "radix 16".

## Test/Build Signals
- File kind: .c translation unit; line count: 6.
- Harness mode: compile.
- Build flags: -std=iso9899:1999 -pedantic-errors.
- Inline expected diagnostics: bogus=1.
