# Research: sources/gcc/gcc/testsuite/rust/compile/issue-3613.rs

## Purpose
- This file preserves a previously reported bug fix by reducing the behavior to one focused regression around a regression testcase pinned to a previously reported GCC Rust issue.
- It explicitly opts into unstable surface area with `no_core`, which means the testcase is checking both syntax/semantic behavior and the compiler's feature-gate wiring.
- The expected outcome is diagnostic-driven rather than runtime-driven: the source embeds 3 `dg-*` diagnostic expectation(s) that define the contract.

## Important APIs/Data Structures
- Key unstable gates in play are `no_core`.
- The reduced program declares enums: `Baz4`.
- The reduced program declares functions: `bar`, `main`.
- The reduced program declares modules: `m1`.

## Control Flow
- Control flow is intentionally shallow; helper functions such as `bar`, `main` mainly exist to provide call sites, signatures, or trait contexts for the diagnostic under test.
- Pattern-driven control flow is central here: the compiler must build and validate match arms, range patterns, or exhaustiveness information before the test can succeed.

## Dependencies
- Crate-level configuration depends on attributes such as `feature(no_core)`, `no_core`, which alter the available runtime, gate set, or internal compiler hooks.
- Most files deliberately depend on `#![no_core]` and hand-written stubs instead of libstd/libcore, keeping the regression isolated to the front end rather than to the shipped standard library.
- Direct module dependencies include `m1`. External `mod foo;` entries also make sibling fixture files part of the compile graph.
- The dejagnu harness is a hard dependency because inline directives control flags and expected diagnostics, for example `// { dg-error "unknown reference for resolved name: .foo." "" { target *-*-* } .-1 }`; `// { dg-error "failed to type resolve root segment" "" { target *-*-* } .-1 }`.

## Integration Points
- The testcase integrates directly with GCC Rust front-end stages: tokenization, parser construction, macro expansion, name resolution, trait/type checking, and diagnostic emission consume this reduced source in sequence.
- Its specific integration boundary is a regression testcase pinned to a previously reported GCC Rust issue, so regressions here usually mean a mismatch between one front-end subsystem and the testsuite's expected Rust behavior.
- Module declarations make integration cross file boundaries, so the test can exercise crate loading, sibling source discovery, or item visibility across compilation units.

## Risks
- These tests are brittle against diagnostic wording and span changes because the embedded `dg-*` checks often pin exact text fragments and sometimes exact source lines.
- Unstable feature coverage can drift when gate names, accepted syntactic forms, or staged stabilization rules change, so these tests may need coordinated updates with front-end feature policy changes.
- Because many files replace standard-library definitions with local stubs, missing lang items or small signature changes can produce secondary failures that obscure the original regression intent.

## Test/Build Signals
- Primary pass/fail signals are encoded inline through dejagnu directives such as `// { dg-error "unknown reference for resolved name: .foo." "" { target *-*-* } .-1 }`; `// { dg-error "failed to type resolve root segment" "" { target *-*-* } .-1 }`.
- Expected diagnostic density is `dg-error=3`.
