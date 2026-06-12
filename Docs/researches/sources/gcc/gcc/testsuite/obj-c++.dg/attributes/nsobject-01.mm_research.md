# Research: sources/gcc/gcc/testsuite/obj-c++.dg/attributes/nsobject-01.mm

## Purpose
- This Objective-C++ testsuite file is a narrowly scoped regression or conformance test. It drives one language feature, parser rule, ABI edge case, or runtime interaction and relies on `dg-*` directives to encode the expected compile-time or run-time outcome.

## Important APIs/Data Structures
- Exercises Objective-C interface declarations as the primary language-level API surface.
- Exercises Objective-C class implementations as the primary language-level API surface.
- Exercises GNU attribute annotations as the primary language-level API surface.
- Exercises untyped Objective-C object references as the primary language-level API surface.
- Key declared types/entities in the file: `AnObj`, `CheckAttrNSObject`.

## Control Flow
- Compilation itself is often the primary control-flow target: the file declares interfaces, categories, or protocols and relies on parsing, semantic analysis, and attribute checking rather than complex runtime logic.
- `dg-do`, `dg-options`, `dg-warning`, `dg-error`, `dg-final`, and related directives determine whether success means compile-only acceptance, diagnosed rejection, assembly/object inspection, or execution.

## Dependencies
- The file depends on GCC Objective-C++ front-end support, the selected runtime/ABI flags, and whatever platform guards are encoded in the `dg-*` directives.
- Harness directives are part of the dependency surface because they pull in target selectors, runtime options, and post-processing helpers: `/* { dg-additional-options "-fsyntax-only -Wno-objc-root-class" } */`; `typedef struct AnObj * __attribute__((NSObject("foo"))) Bad; // { dg-error {wrong number of arguments specified for 'NSObject' attribute} }`; `typedef struct AnObj * __attribute__((NSObject(42))) Wrong; // { dg-error {wrong number of arguments specified for 'NSObject' attribute} }`; `typedef struct AnObj __attribute__((NSObject)) BadRef; // { dg-error {'NSObject' attribute is for pointer types only} }`; `// { dg-error {'NSObject' attribute is for pointer types only} "" { target *-*-* } .-1 }`; `// { dg-error {'retain' attribute is only valid for Objective-C objects} "" { target *-*-* } .-2 }`; ... .

## Integration Points
- The testcase sits at the boundary between Objective-C++ parsing and semantic analysis in GCC and the dejagnu harness that interprets directives and target-specific expectations.

## Risks
- Many Objective-C++ tests are target- and runtime-sensitive; ABI, runtime, or warning-policy differences can change whether the same source is accepted, rejected, or runnable.
- Attribute diagnostics are especially sensitive to front-end wording and placement rules, so message-text assertions can become stale after parser or warning-cleanup changes.
- Directive-based expectations can silently drift from source intent if line numbers or comments move, because many GCC tests bind diagnostics to exact source locations.

## Test/Build Signals
- Primary build/test signals are encoded by the in-file dejagnu directives: `/* { dg-additional-options "-fsyntax-only -Wno-objc-root-class" } */`; `typedef struct AnObj * __attribute__((NSObject("foo"))) Bad; // { dg-error {wrong number of arguments specified for 'NSObject' attribute} }`; `typedef struct AnObj * __attribute__((NSObject(42))) Wrong; // { dg-error {wrong number of arguments specified for 'NSObject' attribute} }`; `typedef struct AnObj __attribute__((NSObject)) BadRef; // { dg-error {'NSObject' attribute is for pointer types only} }`; `// { dg-error {'NSObject' attribute is for pointer types only} "" { target *-*-* } .-1 }`; `// { dg-error {'retain' attribute is only valid for Objective-C objects} "" { target *-*-* } .-2 }`; `__attribute__((NSObject)) struct AnObj *AnotherThing; // { dg-warning {'NSObject' attribute may be put on a typedef only; attribute is ignored} }`; `@end // { dg-error {invalid conversion} }`.
