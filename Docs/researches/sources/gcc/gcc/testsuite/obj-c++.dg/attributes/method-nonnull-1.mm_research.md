# Research: sources/gcc/gcc/testsuite/obj-c++.dg/attributes/method-nonnull-1.mm

## Purpose
- This Objective-C++ testsuite file is a narrowly scoped regression or conformance test. It drives one language feature, parser rule, ABI edge case, or runtime interaction and relies on `dg-*` directives to encode the expected compile-time or run-time outcome.

## Important APIs/Data Structures
- Exercises Objective-C interface declarations as the primary language-level API surface.
- Exercises message send expressions as the primary language-level API surface.
- Exercises GNU attribute annotations as the primary language-level API surface.
- Exercises untyped Objective-C object references as the primary language-level API surface.
- Key declared types/entities in the file: `MyArray`.
- Included headers/modules shape the test environment: `objc/objc.h`, `stdlib.h`.

## Control Flow
- Compilation itself is often the primary control-flow target: the file declares interfaces, categories, or protocols and relies on parsing, semantic analysis, and attribute checking rather than complex runtime logic.
- `dg-do`, `dg-options`, `dg-warning`, `dg-error`, `dg-final`, and related directives determine whether success means compile-only acceptance, diagnosed rejection, assembly/object inspection, or execution.

## Dependencies
- Direct source dependencies come from these includes: `objc/objc.h`, `stdlib.h`.
- The file depends on GCC Objective-C++ front-end support, the selected runtime/ABI flags, and whatever platform guards are encoded in the `dg-*` directives.
- Harness directives are part of the dependency surface because they pull in target selectors, runtime options, and post-processing helpers: `/* { dg-do compile } */`; `/* { dg-options "-Wall" } */`; `/* { dg-additional-options "-Wno-objc-root-class" } */`; `+ (void) removeObject: (id)object __attribute__ ((nonnull (0))); /* { dg-warning "does not refer to a function parameter" } */`; `- (void) removeObject: (id)object __attribute__ ((nonnull (0))); /* { dg-warning "does not refer to a function parameter" } */`; `+ (void) removeObject: (id)object __attribute__ ((nonnull (2))); /* { dg-warning "exceeds the number of function parameters 3" } */`; ... .

## Integration Points
- The testcase sits at the boundary between Objective-C++ parsing and semantic analysis in GCC and the dejagnu harness that interprets directives and target-specific expectations.

## Risks
- Many Objective-C++ tests are target- and runtime-sensitive; ABI, runtime, or warning-policy differences can change whether the same source is accepted, rejected, or runnable.
- Attribute diagnostics are especially sensitive to front-end wording and placement rules, so message-text assertions can become stale after parser or warning-cleanup changes.
- Directive-based expectations can silently drift from source intent if line numbers or comments move, because many GCC tests bind diagnostics to exact source locations.

## Test/Build Signals
- Primary build/test signals are encoded by the in-file dejagnu directives: `/* { dg-do compile } */`; `/* { dg-options "-Wall" } */`; `/* { dg-additional-options "-Wno-objc-root-class" } */`; `+ (void) removeObject: (id)object __attribute__ ((nonnull (0))); /* { dg-warning "does not refer to a function parameter" } */`; `- (void) removeObject: (id)object __attribute__ ((nonnull (0))); /* { dg-warning "does not refer to a function parameter" } */`; `+ (void) removeObject: (id)object __attribute__ ((nonnull (2))); /* { dg-warning "exceeds the number of function parameters 3" } */`; `- (void) removeObject: (id)object __attribute__ ((nonnull (2))); /* { dg-warning "exceeds the number of function parameters 3" } */`; `+ (void) removeObjectAtIndex: (my_size_t)object __attribute__ ((nonnull (1))); /* { dg-warning "refers to parameter type .my_size_t." } */`; ... .
