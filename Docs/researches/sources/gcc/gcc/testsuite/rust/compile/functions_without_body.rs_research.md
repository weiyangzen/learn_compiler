# Research: sources/gcc/gcc/testsuite/rust/compile/functions_without_body.rs

## Purpose
- This file is a narrow Rust front-end testcase for function parsing, qualifiers, and body requirements.
- It explicitly opts into unstable surface area with `no_core`, which means the testcase is checking both syntax/semantic behavior and the compiler's feature-gate wiring.
- The expected outcome is diagnostic-driven rather than runtime-driven: the source embeds 4 `dg-*` diagnostic expectation(s) that define the contract.

## Important APIs/Data Structures
- Key unstable gates in play are `no_core`.
- The reduced program declares structs: `MyStruct`.
- The reduced program declares traits: `X`.
- The reduced program declares functions: `test_a`, `test_b`, `test_c`, `test_d`.

## Control Flow
- The file asks GCC Rust to stop after the `nameresolution` phase, so the interesting control path ends in an early front-end stage instead of full code generation.
- Control flow is intentionally shallow; helper functions such as `test_a`, `test_b`, `test_c`, `test_d` mainly exist to provide call sites, signatures, or trait contexts for the diagnostic under test.
- `impl` blocks or trait implementations introduce a second semantic path where the compiler must resolve associated items, bounds, or receiver types before it can validate the testcase.

## Dependencies
- Crate-level configuration depends on attributes such as `feature(no_core)`, `no_core`, which alter the available runtime, gate set, or internal compiler hooks.
- Most files deliberately depend on `#![no_core]` and hand-written stubs instead of libstd/libcore, keeping the regression isolated to the front end rather than to the shipped standard library.
- The dejagnu harness is a hard dependency because inline directives control flags and expected diagnostics, for example `// { dg-additional-options "-frust-compile-until=nameresolution" }`; `// { dg-error "free function without a body" "" { target *-*-* } .-1 }`; `// { dg-error "associated function in .impl. without body" "" { target *-*-* } .-1 }`.

## Integration Points
- The testcase integrates directly with GCC Rust front-end stages: tokenization, parser construction, macro expansion, name resolution, trait/type checking, and diagnostic emission consume this reduced source in sequence.
- Its specific integration boundary is function parsing, qualifiers, and body requirements, so regressions here usually mean a mismatch between one front-end subsystem and the testsuite's expected Rust behavior.

## Risks
- These tests are brittle against diagnostic wording and span changes because the embedded `dg-*` checks often pin exact text fragments and sometimes exact source lines.
- Unstable feature coverage can drift when gate names, accepted syntactic forms, or staged stabilization rules change, so these tests may need coordinated updates with front-end feature policy changes.
- Because many files replace standard-library definitions with local stubs, missing lang items or small signature changes can produce secondary failures that obscure the original regression intent.

## Test/Build Signals
- Primary pass/fail signals are encoded inline through dejagnu directives such as `// { dg-additional-options "-frust-compile-until=nameresolution" }`; `// { dg-error "free function without a body" "" { target *-*-* } .-1 }`; `// { dg-error "associated function in .impl. without body" "" { target *-*-* } .-1 }`.
- Expected diagnostic density is `dg-error=4`.
- The compile-until flag makes completion of `nameresolution` itself a build signal; later lowering or codegen phases are intentionally out of scope.
