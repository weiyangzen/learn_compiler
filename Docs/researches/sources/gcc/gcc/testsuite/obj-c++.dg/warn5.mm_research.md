# Research: sources/gcc/gcc/testsuite/obj-c++.dg/warn5.mm

## Purpose
This file is a warning-regression test for Objective-C++ mode. It checks that ordinary C++ diagnostics remain correct when the same source is compiled as Objective-C++, and specifically that no stray Objective-C metadata diagnostics leak into a pure C++ warning/error scenario.

## Important APIs/Data Structures
The source defines three free functions, `X`, `Y`, and `Z`, and a small `struct A` with two member functions, `foo()` and `bar()`. It introduces a pointer-to-member-function typedef, `typedef void (A::*pmf)();`, then performs invalid pointer arithmetic on member-function pointers.

Two static/global initializers are central to the test: `static int mememe = &A::foo - &A::bar;` and `pmf b = &A::foo-1;`. The body of `main()` also contains `y=X(Y-Z);`, which is intentionally ill-formed because it subtracts function names rather than invoking them.

## Control Flow
There is almost no runtime behavior here; the file’s value is in compile-time semantic checking. Parsing creates the declarations, then the compiler should reject or diagnose the invalid expressions during type checking and initialization analysis.

If the compiler continued past those diagnostics, `main()` would have no meaningful runtime role. The test therefore uses control flow only as a container for additional invalid syntax/semantics.

## Dependencies
The only explicit harness dependency is `// { dg-do assemble }`, which means the test stops at assembly generation and does not need to link or run. `// { dg-options "-Wpointer-arith" }` enables the warning mode that historically interacted badly with Objective-C++ compilation.

The source depends on core C++ semantics for member-function pointers, overload-free function names, and arithmetic constraints. No Foundation or Objective-C runtime headers are involved.

## Integration Points
The integration point is the GCC front end’s Objective-C++ compilation path. The same AST and diagnostics that would be used for C++ expressions are being exercised under a language mode that also supports Objective-C constructs, even though the file itself does not use any Objective-C syntax.

This makes the test a guard against front-end contamination: Objective-C++ mode must preserve normal C++ diagnostics and must not emit metadata-specific messages that would confuse users or break expected DejaGnu matching.

## Risks
The `dg-error` markers are intentionally broad (`""`), so the test is about the presence of diagnostics rather than their exact text. That makes it robust across message wording changes, but it also means subtle quality regressions in message phrasing would not be caught.

Because the file assembles only, backend issues are largely out of scope. The main risk area is semantic analysis around invalid pointer arithmetic in Objective-C++ mode.

## Test/Build Signals
`dg-do assemble` identifies this as a compile-only regression test. `-Wpointer-arith` is the key build signal because the file intentionally trips expressions that should trigger diagnostics under that warning regime.

The leading comment notes that this is a replica of `warn5.C`, which signals deliberate parity with an existing C++ regression test and confirms that the Objective-C++ port should behave the same way.
