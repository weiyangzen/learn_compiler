# Research: sources/gcc/gcc/testsuite/rust/compile/link_section-malformed.rs

## Purpose
- This file is a narrow Rust front-end testcase for linkage-related attribute parsing.
- It explicitly opts into unstable surface area with `no_core`, which means the testcase is checking both syntax/semantic behavior and the compiler's feature-gate wiring.
- The expected outcome is diagnostic-driven rather than runtime-driven: the source embeds 1 `dg-*` diagnostic expectation(s) that define the contract.

## Important APIs/Data Structures
- Key unstable gates in play are `no_core`.
- Important attributes visible to the front end include `link_section`.
- The reduced program declares statics/constants: `VAR1`.

## Control Flow
- There is little or no runtime flow. Most of the value comes from item declarations whose acceptance or rejection is decided during parsing, macro expansion, name resolution, or type checking.

## Dependencies
- Crate-level configuration depends on attributes such as `feature(no_core)`, `no_core`, which alter the available runtime, gate set, or internal compiler hooks.
- Most files deliberately depend on `#![no_core]` and hand-written stubs instead of libstd/libcore, keeping the regression isolated to the front end rather than to the shipped standard library.
- The dejagnu harness is a hard dependency because inline directives control flags and expected diagnostics, for example `// { dg-options "-w" }`; `#[link_section] // { dg-error "malformed .link_section. attribute input" }`; `// { dg-note "must be of the form" "" { target *-*-* } .-3 }`.

## Integration Points
- The testcase integrates directly with GCC Rust front-end stages: tokenization, parser construction, macro expansion, name resolution, trait/type checking, and diagnostic emission consume this reduced source in sequence.
- Its specific integration boundary is linkage-related attribute parsing, so regressions here usually mean a mismatch between one front-end subsystem and the testsuite's expected Rust behavior.

## Risks
- These tests are brittle against diagnostic wording and span changes because the embedded `dg-*` checks often pin exact text fragments and sometimes exact source lines.
- Unstable feature coverage can drift when gate names, accepted syntactic forms, or staged stabilization rules change, so these tests may need coordinated updates with front-end feature policy changes.
- Because many files replace standard-library definitions with local stubs, missing lang items or small signature changes can produce secondary failures that obscure the original regression intent.

## Test/Build Signals
- Primary pass/fail signals are encoded inline through dejagnu directives such as `// { dg-options "-w" }`; `#[link_section] // { dg-error "malformed .link_section. attribute input" }`; `// { dg-note "must be of the form" "" { target *-*-* } .-3 }`.
- Expected diagnostic density is `dg-error=1`.
