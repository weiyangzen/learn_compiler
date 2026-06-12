# Research: sources/gcc/gcc/testsuite/obj-c++.dg/attributes/proto-attribute-3.mm

## Purpose
- This Objective-C++ testsuite file is a narrowly scoped regression or conformance test. It drives one language feature, parser rule, ABI edge case, or runtime interaction and relies on `dg-*` directives to encode the expected compile-time or run-time outcome.

## Important APIs/Data Structures
- Exercises Objective-C interface declarations as the primary language-level API surface.
- Exercises Objective-C protocol declarations as the primary language-level API surface.
- Exercises forward class declarations as the primary language-level API surface.
- Exercises message send expressions as the primary language-level API surface.
- Exercises GNU attribute annotations as the primary language-level API surface.
- Exercises untyped Objective-C object references as the primary language-level API surface.
- Key declared types/entities in the file: `Class4`, `Class1`, `Class2`, `Class3`, `declarations`, `DeprecatedProtocol1`, `NonDeprecatedProtocol1`, `Protocol2`, and 2 more.
- Included headers/modules shape the test environment: `stdlib.h`, `objc/objc.h`, `objc/runtime.h`.

## Control Flow
- Compilation itself is often the primary control-flow target: the file declares interfaces, categories, or protocols and relies on parsing, semantic analysis, and attribute checking rather than complex runtime logic.
- `dg-do`, `dg-options`, `dg-warning`, `dg-error`, `dg-final`, and related directives determine whether success means compile-only acceptance, diagnosed rejection, assembly/object inspection, or execution.

## Dependencies
- Direct source dependencies come from these includes: `stdlib.h`, `objc/objc.h`, `objc/runtime.h`.
- The file depends on GCC Objective-C++ front-end support, the selected runtime/ABI flags, and whatever platform guards are encoded in the `dg-*` directives.
- Harness directives are part of the dependency surface because they pull in target selectors, runtime options, and post-processing helpers: `/* { dg-do compile } */`; `/* { dg-skip-if "No API#2 pre-Darwin9" { *-*-darwin[5-8]* } { "-fnext-runtime" } { "" } } */`; `/* { dg-additional-options "-Wno-objc-root-class" } */`; `@protocol Protocol2 <DeprecatedProtocol1> /* { dg-warning "is deprecated" } */`; `@protocol Protocol4 <NonDeprecatedProtocol1, DeprecatedProtocol1> /* { dg-warning "is deprecated" } */`; `@interface Class1 <DeprecatedProtocol1> /* { dg-warning "is deprecated" } */`; ... .

## Integration Points
- The testcase sits at the boundary between Objective-C++ parsing and semantic analysis in GCC and the dejagnu harness that interprets directives and target-specific expectations.
- Compiler/runtime option directives are an integration point because they switch runtime families, ABI behavior, exception models, or LTO handling without changing the source body.

## Risks
- Many Objective-C++ tests are target- and runtime-sensitive; ABI, runtime, or warning-policy differences can change whether the same source is accepted, rejected, or runnable.
- Attribute diagnostics are especially sensitive to front-end wording and placement rules, so message-text assertions can become stale after parser or warning-cleanup changes.
- Directive-based expectations can silently drift from source intent if line numbers or comments move, because many GCC tests bind diagnostics to exact source locations.

## Test/Build Signals
- Primary build/test signals are encoded by the in-file dejagnu directives: `/* { dg-do compile } */`; `/* { dg-skip-if "No API#2 pre-Darwin9" { *-*-darwin[5-8]* } { "-fnext-runtime" } { "" } } */`; `/* { dg-additional-options "-Wno-objc-root-class" } */`; `@protocol Protocol2 <DeprecatedProtocol1> /* { dg-warning "is deprecated" } */`; `@protocol Protocol4 <NonDeprecatedProtocol1, DeprecatedProtocol1> /* { dg-warning "is deprecated" } */`; `@interface Class1 <DeprecatedProtocol1> /* { dg-warning "is deprecated" } */`; `@interface Class3 <NonDeprecatedProtocol1, DeprecatedProtocol1> /* { dg-warning "is deprecated" } */`; `@interface Class2 (Category1) <DeprecatedProtocol1> /* { dg-warning "is deprecated" } */`; ... .
