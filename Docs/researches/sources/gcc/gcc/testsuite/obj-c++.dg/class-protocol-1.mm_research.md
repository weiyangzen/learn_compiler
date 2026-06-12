# Research: sources/gcc/gcc/testsuite/obj-c++.dg/class-protocol-1.mm

## Purpose
- This Objective-C++ testsuite file is a narrowly scoped regression or conformance test. It drives one language feature, parser rule, ABI edge case, or runtime interaction and relies on `dg-*` directives to encode the expected compile-time or run-time outcome.

## Important APIs/Data Structures
- Exercises Objective-C interface declarations as the primary language-level API surface.
- Exercises Objective-C class implementations as the primary language-level API surface.
- Exercises Objective-C protocol declarations as the primary language-level API surface.
- Exercises message send expressions as the primary language-level API surface.
- Exercises untyped Objective-C object references as the primary language-level API surface.
- Key declared types/entities in the file: `MyClass1`, `MyClass2`, `MyClass3`, `MyClass4`, `MyOtherClass1`, `MyProto1`, `MyProto2`, `MyProto3`, and 7 more.
- Included headers/modules shape the test environment: `objc/objc.h`, `../objc-obj-c++-shared/runtime.h`.

## Control Flow
- Where `main()` exists, it drives the testcase directly by instantiating Objective-C++ entities, sending messages, or executing runtime checks.
- Compilation itself is often the primary control-flow target: the file declares interfaces, categories, or protocols and relies on parsing, semantic analysis, and attribute checking rather than complex runtime logic.
- `dg-do`, `dg-options`, `dg-warning`, `dg-error`, `dg-final`, and related directives determine whether success means compile-only acceptance, diagnosed rejection, assembly/object inspection, or execution.

## Dependencies
- Direct source dependencies come from these includes: `objc/objc.h`, `../objc-obj-c++-shared/runtime.h`.
- The file depends on GCC Objective-C++ front-end support, the selected runtime/ABI flags, and whatever platform guards are encoded in the `dg-*` directives.
- Harness directives are part of the dependency surface because they pull in target selectors, runtime options, and post-processing helpers: `/* { dg-do compile } */`; `// { dg-additional-options "-Wno-objc-root-class" }`; `[clsP1 doItInstance1]; /* { dg-warning "instead of" } */`; `[clsP1 doItClass2]; /* { dg-warning "not found in protocol" } */`; `[clsP1 doItInstance2]; /* { dg-warning "not found in protocol" } */`; `[clsP2 doItClass1]; /* { dg-warning "not found in protocol" } */`; ... .

## Integration Points
- The testcase sits at the boundary between Objective-C++ parsing and semantic analysis in GCC and the dejagnu harness that interprets directives and target-specific expectations.

## Risks
- Many Objective-C++ tests are target- and runtime-sensitive; ABI, runtime, or warning-policy differences can change whether the same source is accepted, rejected, or runnable.
- Directive-based expectations can silently drift from source intent if line numbers or comments move, because many GCC tests bind diagnostics to exact source locations.

## Test/Build Signals
- Primary build/test signals are encoded by the in-file dejagnu directives: `/* { dg-do compile } */`; `// { dg-additional-options "-Wno-objc-root-class" }`; `[clsP1 doItInstance1]; /* { dg-warning "instead of" } */`; `[clsP1 doItClass2]; /* { dg-warning "not found in protocol" } */`; `[clsP1 doItInstance2]; /* { dg-warning "not found in protocol" } */`; `[clsP2 doItClass1]; /* { dg-warning "not found in protocol" } */`; `[clsP2 doItInstance1]; /* { dg-warning "not found in protocol" } */`; `[clsP2 doItInstance2]; /* { dg-warning "instead of" } */`; ... .
- A successful build may also be followed by execution of `main()` when `dg-do run` is present, turning runtime exit status into an additional signal.
