# Research: sources/gcc/gcc/testsuite/rust/compile/macros/mbe/macro-issue1400-2.rs

## Purpose
- This file is a compile-only Rust testsuite case that targets declarative macro matching and expansion edge cases in the `macro_rules!` expander and matcher.
- It explicitly opts into unstable surface area with `no_core`, which means the testcase is checking both syntax/semantic behavior and the compiler's feature-gate wiring.
- The expected outcome is diagnostic-driven rather than runtime-driven: the source embeds 1 `dg-*` diagnostic expectation(s) that define the contract.

## Important APIs/Data Structures
- Key unstable gates in play are `no_core`.
- The file defines macros such as `foo`, making macro expansion itself part of the exercised API surface.
- The reduced program declares structs: `S`.
- The reduced program declares traits: `Foo`, `Bar`, `Baz`, `Qux`.
- The reduced program declares functions: `bar`.

## Control Flow
- Control flow is intentionally shallow; helper functions such as `bar` mainly exist to provide call sites, signatures, or trait contexts for the diagnostic under test.
- `impl` blocks or trait implementations introduce a second semantic path where the compiler must resolve associated items, bounds, or receiver types before it can validate the testcase.
- For macro-focused files, control first moves through matcher parsing and expansion, then through the front-end stage that consumes the expanded tokens.

## Dependencies
- Crate-level configuration depends on attributes such as `feature(no_core)`, `no_core`, which alter the available runtime, gate set, or internal compiler hooks.
- Most files deliberately depend on `#![no_core]` and hand-written stubs instead of libstd/libcore, keeping the regression isolated to the front end rather than to the shipped standard library.
- The dejagnu harness is a hard dependency because inline directives control flags and expected diagnostics, for example `// { dg-error "different amount of matches used in merged repetitions: expected 4, got 1" "" { target *-*-* } .-1 }`.

## Integration Points
- The testcase integrates directly with GCC Rust front-end stages: tokenization, parser construction, macro expansion, name resolution, trait/type checking, and diagnostic emission consume this reduced source in sequence.
- Its specific integration boundary is declarative macro matching and expansion edge cases, so regressions here usually mean a mismatch between one front-end subsystem and the testsuite's expected Rust behavior.
- Declarative macro files sit on the handoff between matcher parsing and the normal parser that consumes expanded token trees, making them sensitive to both expansion and post-expansion parsing.

## Risks
- These tests are brittle against diagnostic wording and span changes because the embedded `dg-*` checks often pin exact text fragments and sometimes exact source lines.
- Unstable feature coverage can drift when gate names, accepted syntactic forms, or staged stabilization rules change, so these tests may need coordinated updates with front-end feature policy changes.
- Macro regressions are prone to phase-order bugs: a fix in token matching, expansion hygiene, or post-expansion parsing can surface new behavior in other macro tests that share the same expander machinery.
- Because many files replace standard-library definitions with local stubs, missing lang items or small signature changes can produce secondary failures that obscure the original regression intent.

## Test/Build Signals
- Primary pass/fail signals are encoded inline through dejagnu directives such as `// { dg-error "different amount of matches used in merged repetitions: expected 4, got 1" "" { target *-*-* } .-1 }`.
- Expected diagnostic density is `dg-error=1`.
