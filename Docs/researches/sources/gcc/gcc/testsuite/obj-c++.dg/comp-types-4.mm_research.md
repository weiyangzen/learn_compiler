# Research: sources/gcc/gcc/testsuite/obj-c++.dg/comp-types-4.mm

## Purpose
- This Objective-C++ testsuite file is a narrowly scoped regression or conformance test. It drives one language feature, parser rule, ABI edge case, or runtime interaction and relies on `dg-*` directives to encode the expected compile-time or run-time outcome.

## Important APIs/Data Structures
- Exercises Objective-C protocol declarations as the primary language-level API surface.
- Exercises untyped Objective-C object references as the primary language-level API surface.
- Key declared types/entities in the file: `MyProtocolA`, `MyProtocolB`, `MyProtocolAB`, `MyProtocolAC`.
- Included headers/modules shape the test environment: `objc/objc.h`.

## Control Flow
- Where `main()` exists, it drives the testcase directly by instantiating Objective-C++ entities, sending messages, or executing runtime checks.
- `dg-do`, `dg-options`, `dg-warning`, `dg-error`, `dg-final`, and related directives determine whether success means compile-only acceptance, diagnosed rejection, assembly/object inspection, or execution.

## Dependencies
- Direct source dependencies come from these includes: `objc/objc.h`.
- The file depends on GCC Objective-C++ front-end support, the selected runtime/ABI flags, and whatever platform guards are encoded in the `dg-*` directives.
- Harness directives are part of the dependency surface because they pull in target selectors, runtime options, and post-processing helpers: `/* { dg-do compile } */`; `obj_a = obj_b; /* { dg-warning "does not conform" } */`; `obj_b = obj_a; /* { dg-warning "does not conform" } */`; `obj_b = obj_ac; /* { dg-warning "does not conform" } */`; `obj_ab = obj_a; /* { dg-warning "does not conform" } */`; `obj_ab = obj_b; /* { dg-warning "does not conform" } */`; ... .

## Integration Points
- The testcase sits at the boundary between Objective-C++ parsing and semantic analysis in GCC and the dejagnu harness that interprets directives and target-specific expectations.

## Risks
- Many Objective-C++ tests are target- and runtime-sensitive; ABI, runtime, or warning-policy differences can change whether the same source is accepted, rejected, or runnable.
- Directive-based expectations can silently drift from source intent if line numbers or comments move, because many GCC tests bind diagnostics to exact source locations.

## Test/Build Signals
- Primary build/test signals are encoded by the in-file dejagnu directives: `/* { dg-do compile } */`; `obj_a = obj_b; /* { dg-warning "does not conform" } */`; `obj_b = obj_a; /* { dg-warning "does not conform" } */`; `obj_b = obj_ac; /* { dg-warning "does not conform" } */`; `obj_ab = obj_a; /* { dg-warning "does not conform" } */`; `obj_ab = obj_b; /* { dg-warning "does not conform" } */`; `obj_ab = obj_ac; /* { dg-warning "does not conform" } */`; `obj_ac = obj_a; /* { dg-warning "does not conform" } */`; ... .
- A successful build may also be followed by execution of `main()` when `dg-do run` is present, turning runtime exit status into an additional signal.
