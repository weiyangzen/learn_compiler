# Research: sources/gcc/gcc/testsuite/obj-c++.dg/warn7.mm

## Purpose
This test covers PR `c++/50757` in Objective-C++ mode. It verifies that nonnull-attribute diagnostics can be suppressed with `-Wno-nonnull` even when the call site uses a constant null pointer value.

## Important APIs/Data Structures
The file declares `extern void *f (void *__s) __attribute__ ((__nonnull__ (1)));`, attaching GCC’s `nonnull` attribute to the first parameter. `main()` defines `void* const s = 0;` and passes it to `f(s);`.

There are no additional data structures. The interesting API surface is the function attribute and the compiler’s null-argument warning logic.

## Control Flow
`main()` initializes a constant null pointer and calls `f`. The program body is irrelevant at runtime; the compiler’s static analysis of the known-null argument is what the test is targeting.

The semantic path is simple: parse the attribute, propagate it into the call expression, then decide whether `-Wno-nonnull` suppresses the normally expected warning.

## Dependencies
The file depends on `// { dg-options "-Wformat -Wno-nonnull" }`. The inclusion of `-Wformat` is incidental here; the crucial part is `-Wno-nonnull`, which should disable the attribute-driven warning path.

No headers or Objective-C runtime declarations are needed. The test relies only on GCC attribute parsing and warning emission under Objective-C++ mode.

## Integration Points
This case integrates with the shared C-family warning subsystem, specifically the logic that handles `nonnull` attributes on function declarations. Compiling as Objective-C++ ensures the language front end does not accidentally re-enable or mis-handle the warning compared with plain C++.

It is also a small check that constant propagation of `void* const s = 0` still feeds the warning engine consistently.

## Risks
The test is narrow: it only covers a direct call with a compile-time null constant. It would not catch failures involving templates, overload resolution, indirect calls, or Objective-C message sends that carry equivalent attributes.

Because the harness expectation is implicit rather than attached to a `dg-bogus` marker, the test mainly protects against an unexpected emitted warning. It does not constrain exact diagnostic wording or alternative analysis strategies.

## Test/Build Signals
The main signal is the `dg-options` line with `-Wno-nonnull`. The PR comment documents the regression origin, and the presence of a `nonnull` attribute on the declaration identifies the exact warning path being exercised.

The lack of runtime directives indicates compile-only validation. Any failure is expected to come from warning emission during front-end analysis.
