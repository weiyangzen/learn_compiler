# Research: sources/gcc/gcc/testsuite/rust/compile/issue-3033.rs

## Purpose
- This file preserves a previously reported bug fix by reducing the behavior to one focused regression around a regression testcase pinned to a previously reported GCC Rust issue.
- It explicitly opts into unstable surface area with `no_core`, `negative_impls`, `lang_items`, which means the testcase is checking both syntax/semantic behavior and the compiler's feature-gate wiring.
- The expected outcome is diagnostic-driven rather than runtime-driven: the source embeds 3 `dg-*` diagnostic expectation(s) that define the contract.

## Important APIs/Data Structures
- Key unstable gates in play are `no_core`, `negative_impls`, `lang_items`.
- Lang-item hooks are part of the testcase surface: `copy`, `sized`, `deref`, `deref_mut`.
- Important attributes visible to the front end include `lang`, `stable`, `repr`, `inline`, `rustc_const_stable`, `rustc_diagnostic_item`, `must_use`.
- The file defines macros such as `impl_copy`, making macro expansion itself part of the exercised API surface.
- The reduced program declares structs: `UnsafeCell`, `Cell`.
- The reduced program declares traits: `Copy`, `Sized`, `Deref`, `DerefMut`.
- The reduced program declares type-level items: `Target`.
- The reduced program declares statics/constants: `fn`.
- The reduced program declares functions: `get`, `deref`, `never`, `deref_mut`, `new`.
- The reduced program declares modules: `copy_impls`.

## Control Flow
- Control flow is intentionally shallow; helper functions such as `get`, `deref`, `never`, `deref_mut`, `new` mainly exist to provide call sites, signatures, or trait contexts for the diagnostic under test.
- `impl` blocks or trait implementations introduce a second semantic path where the compiler must resolve associated items, bounds, or receiver types before it can validate the testcase.
- For macro-focused files, control first moves through matcher parsing and expansion, then through the front-end stage that consumes the expanded tokens.

## Dependencies
- Crate-level configuration depends on attributes such as `feature(no_core)`, `no_core`, `feature(negative_impls, lang_items)`, which alter the available runtime, gate set, or internal compiler hooks.
- Most files deliberately depend on `#![no_core]` and hand-written stubs instead of libstd/libcore, keeping the regression isolated to the front end rather than to the shipped standard library.
- Direct module dependencies include `copy_impls`. External `mod foo;` entries also make sibling fixture files part of the compile graph.
- In-file imports such as `super::Copy` define the local namespace that name resolution and trait lookup operate on.
- The dejagnu harness is a hard dependency because inline directives control flags and expected diagnostics, for example `// { dg-warning "field is never read" "" { target *-*-* } .-1 }`; `// { dg-warning "unused name" "" { target *-*-* } .-1 }`.

## Integration Points
- The testcase integrates directly with GCC Rust front-end stages: tokenization, parser construction, macro expansion, name resolution, trait/type checking, and diagnostic emission consume this reduced source in sequence.
- Its specific integration boundary is a regression testcase pinned to a previously reported GCC Rust issue, so regressions here usually mean a mismatch between one front-end subsystem and the testsuite's expected Rust behavior.
- Module declarations make integration cross file boundaries, so the test can exercise crate loading, sibling source discovery, or item visibility across compilation units.

## Risks
- These tests are brittle against diagnostic wording and span changes because the embedded `dg-*` checks often pin exact text fragments and sometimes exact source lines.
- Unstable feature coverage can drift when gate names, accepted syntactic forms, or staged stabilization rules change, so these tests may need coordinated updates with front-end feature policy changes.
- Macro regressions are prone to phase-order bugs: a fix in token matching, expansion hygiene, or post-expansion parsing can surface new behavior in other macro tests that share the same expander machinery.
- Because many files replace standard-library definitions with local stubs, missing lang items or small signature changes can produce secondary failures that obscure the original regression intent.

## Test/Build Signals
- Primary pass/fail signals are encoded inline through dejagnu directives such as `// { dg-warning "field is never read" "" { target *-*-* } .-1 }`; `// { dg-warning "unused name" "" { target *-*-* } .-1 }`.
- Expected diagnostic density is `dg-warning=3`.
