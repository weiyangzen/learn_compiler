# Research: sources/gcc/gcc/testsuite/rust/compile/issue-3836.rs

## Purpose
- This file preserves a previously reported bug fix by reducing the behavior to one focused regression around a regression testcase pinned to a previously reported GCC Rust issue.
- It explicitly opts into unstable surface area with `no_core`, `lang_items`, which means the testcase is checking both syntax/semantic behavior and the compiler's feature-gate wiring.
- The success condition is usually successful compilation of the reduced snippet, so the file serves as a non-crashing acceptance test for the targeted language path.

## Important APIs/Data Structures
- Key unstable gates in play are `no_core`, `lang_items`.
- Lang-item hooks are part of the testcase surface: `None`, `Some`, `sized`, `eq`, `partial_ord`.
- Important attributes visible to the front end include `lang`.
- The reduced program declares structs: `Foo`.
- The reduced program declares enums: `Option`, `Ordering`.
- The reduced program declares traits: `Sized`, `PartialEq`, `PartialOrd`.
- The reduced program declares functions: `eq`, `ne`, `partial_cmp`.
- The reduced program declares modules: `core`, `option`, `marker`, `cmp`.

## Control Flow
- Control flow is intentionally shallow; helper functions such as `eq`, `ne`, `partial_cmp` mainly exist to provide call sites, signatures, or trait contexts for the diagnostic under test.
- `impl` blocks or trait implementations introduce a second semantic path where the compiler must resolve associated items, bounds, or receiver types before it can validate the testcase.

## Dependencies
- Crate-level configuration depends on attributes such as `feature(no_core)`, `no_core`, `feature(lang_items)`, which alter the available runtime, gate set, or internal compiler hooks.
- Most files deliberately depend on `#![no_core]` and hand-written stubs instead of libstd/libcore, keeping the regression isolated to the front end rather than to the shipped standard library.
- Direct module dependencies include `core`, `option`, `marker`, `cmp`. External `mod foo;` entries also make sibling fixture files part of the compile graph.
- In-file imports such as `super::marker::Sized`, `super::option::Option`, `core::cmp::{Ordering, PartialEq, PartialOrd}`, `core::marker::Sized`, `core::option::Option` define the local namespace that name resolution and trait lookup operate on.
- The dejagnu harness is a hard dependency because inline directives control flags and expected diagnostics, for example `// { dg-options "-w" }`.

## Integration Points
- The testcase integrates directly with GCC Rust front-end stages: tokenization, parser construction, macro expansion, name resolution, trait/type checking, and diagnostic emission consume this reduced source in sequence.
- Its specific integration boundary is a regression testcase pinned to a previously reported GCC Rust issue, so regressions here usually mean a mismatch between one front-end subsystem and the testsuite's expected Rust behavior.
- Module declarations make integration cross file boundaries, so the test can exercise crate loading, sibling source discovery, or item visibility across compilation units.

## Risks
- Unstable feature coverage can drift when gate names, accepted syntactic forms, or staged stabilization rules change, so these tests may need coordinated updates with front-end feature policy changes.
- Because many files replace standard-library definitions with local stubs, missing lang items or small signature changes can produce secondary failures that obscure the original regression intent.

## Test/Build Signals
- Primary pass/fail signals are encoded inline through dejagnu directives such as `// { dg-options "-w" }`.
- No explicit `dg-error`/`dg-warning` expectations are present, so the file mainly guards against rejection, ICEs, or phase-specific crashes.
