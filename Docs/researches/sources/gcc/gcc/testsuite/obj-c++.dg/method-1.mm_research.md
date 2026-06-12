# Research: sources/gcc/gcc/testsuite/obj-c++.dg/method-1.mm

## Purpose
- This Objective-C++ testsuite file is a narrowly scoped regression or conformance test. It drives one language feature, parser rule, ABI edge case, or runtime interaction and relies on `dg-*` directives to encode the expected compile-time or run-time outcome.

## Important APIs/Data Structures
- Exercises Objective-C interface declarations as the primary language-level API surface.
- Exercises forward class declarations as the primary language-level API surface.
- Exercises message send expressions as the primary language-level API surface.
- Exercises untyped Objective-C object references as the primary language-level API surface.
- Key declared types/entities in the file: `removes`, `Int1`, `Int2`.
- Included headers/modules shape the test environment: `objc/objc.h`.

## Control Flow
- Where `main()` exists, it drives the testcase directly by instantiating Objective-C++ entities, sending messages, or executing runtime checks.
- Compilation itself is often the primary control-flow target: the file declares interfaces, categories, or protocols and relies on parsing, semantic analysis, and attribute checking rather than complex runtime logic.
- `dg-do`, `dg-options`, `dg-warning`, `dg-error`, `dg-final`, and related directives determine whether success means compile-only acceptance, diagnosed rejection, assembly/object inspection, or execution.

## Dependencies
- Direct source dependencies come from these includes: `objc/objc.h`.
- The file depends on GCC Objective-C++ front-end support, the selected runtime/ABI flags, and whatever platform guards are encoded in the `dg-*` directives.
- Harness directives are part of the dependency surface because they pull in target selectors, runtime options, and post-processing helpers: `/* { dg-do compile } */`; `// { dg-additional-options "-Wno-objc-root-class" }`; `- (Int1 *)instanceMethod:(Int2 *)arg; /* { dg-bogus "using" } */`; `- (int)instanceMethod:(int)arg; /* { dg-bogus "also found" } */`; `id i = [(Int2 *)[Int1 classMethod1] int2Method]; /* { dg-line i_def } */`; `/* { dg-bogus "may not respond to" "" { target *-*-* } i_def } */`; ... .

## Integration Points
- The testcase sits at the boundary between Objective-C++ parsing and semantic analysis in GCC and the dejagnu harness that interprets directives and target-specific expectations.

## Risks
- Many Objective-C++ tests are target- and runtime-sensitive; ABI, runtime, or warning-policy differences can change whether the same source is accepted, rejected, or runnable.
- Directive-based expectations can silently drift from source intent if line numbers or comments move, because many GCC tests bind diagnostics to exact source locations.

## Test/Build Signals
- Primary build/test signals are encoded by the in-file dejagnu directives: `/* { dg-do compile } */`; `// { dg-additional-options "-Wno-objc-root-class" }`; `- (Int1 *)instanceMethod:(Int2 *)arg; /* { dg-bogus "using" } */`; `- (int)instanceMethod:(int)arg; /* { dg-bogus "also found" } */`; `id i = [(Int2 *)[Int1 classMethod1] int2Method]; /* { dg-line i_def } */`; `/* { dg-bogus "may not respond to" "" { target *-*-* } i_def } */`; `int j = [(Int2 *)[Int2 classMethod2] instanceMethod: 45]; /* { dg-bogus "multiple methods" } */`; `/* { dg-bogus "invalid conversion" "" { target *-*-* } i_def } */`; ... .
- A successful build may also be followed by execution of `main()` when `dg-do run` is present, turning runtime exit status into an additional signal.
