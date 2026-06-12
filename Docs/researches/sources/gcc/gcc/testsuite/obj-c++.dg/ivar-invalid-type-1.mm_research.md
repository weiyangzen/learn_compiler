# Research: sources/gcc/gcc/testsuite/obj-c++.dg/ivar-invalid-type-1.mm

## Purpose
- This Objective-C++ testsuite file is a narrowly scoped regression or conformance test. It drives one language feature, parser rule, ABI edge case, or runtime interaction and relies on `dg-*` directives to encode the expected compile-time or run-time outcome.

## Important APIs/Data Structures
- Exercises Objective-C interface declarations as the primary language-level API surface.
- Key declared types/entities in the file: `MyRootClass`, `MySubClass`.
- Included headers/modules shape the test environment: `objc/objc.h`.

## Control Flow
- Compilation itself is often the primary control-flow target: the file declares interfaces, categories, or protocols and relies on parsing, semantic analysis, and attribute checking rather than complex runtime logic.
- `dg-do`, `dg-options`, `dg-warning`, `dg-error`, `dg-final`, and related directives determine whether success means compile-only acceptance, diagnosed rejection, assembly/object inspection, or execution.

## Dependencies
- Direct source dependencies come from these includes: `objc/objc.h`.
- The file depends on GCC Objective-C++ front-end support, the selected runtime/ABI flags, and whatever platform guards are encoded in the `dg-*` directives.
- Harness directives are part of the dependency surface because they pull in target selectors, runtime options, and post-processing helpers: `/* { dg-do compile } */`; `// { dg-additional-options "-Wno-objc-root-class" }`; `extern int b; /* { dg-error "invalid type" } */`; `static int c; /* { dg-error "invalid type" } */`; `inline int d; /* { dg-error "declared as an .inline." } */`; `typedef int e; /* { dg-error "invalid type" } */`; ... .

## Integration Points
- The testcase sits at the boundary between Objective-C++ parsing and semantic analysis in GCC and the dejagnu harness that interprets directives and target-specific expectations.

## Risks
- Many Objective-C++ tests are target- and runtime-sensitive; ABI, runtime, or warning-policy differences can change whether the same source is accepted, rejected, or runnable.
- Directive-based expectations can silently drift from source intent if line numbers or comments move, because many GCC tests bind diagnostics to exact source locations.

## Test/Build Signals
- Primary build/test signals are encoded by the in-file dejagnu directives: `/* { dg-do compile } */`; `// { dg-additional-options "-Wno-objc-root-class" }`; `extern int b; /* { dg-error "invalid type" } */`; `static int c; /* { dg-error "invalid type" } */`; `inline int d; /* { dg-error "declared as an .inline." } */`; `typedef int e; /* { dg-error "invalid type" } */`; `__thread int f; /* { dg-error "invalid type" } */`.
