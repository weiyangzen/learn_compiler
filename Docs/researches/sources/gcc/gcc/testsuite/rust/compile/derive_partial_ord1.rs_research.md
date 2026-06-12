# Research: sources/gcc/gcc/testsuite/rust/compile/derive_partial_ord1.rs

## Purpose
- This file is a narrow Rust front-end testcase for derive macro expansion against hand-written core traits and lang items.
- It explicitly opts into unstable surface area with `no_core`, `intrinsics`, `lang_items`, `clamp`, which means the testcase is checking both syntax/semantic behavior and the compiler's feature-gate wiring.
- The success condition is usually successful compilation of the reduced snippet, so the file serves as a non-crashing acceptance test for the targeted language path.

## Important APIs/Data Structures
- Key unstable gates in play are `no_core`, `intrinsics`, `lang_items`, `clamp`.
- Lang-item hooks are part of the testcase surface: `None`, `Some`, `phantom_data`, `structural_peq`, `structural_teq`, `sized`, `eq`, `partial_ord`, and 2 more.
- Important attributes visible to the front end include `rustc_diagnostic_item`, `stable`, `lang`, `unstable`, `rustc_on_unimplemented`, `derive`, `fundamental`, `rustc_specialization_trait`, `doc`, `must_use`, and 2 more.
- Macro call sites that drive parsing or expansion include `assert_eq`, `assert`.
- The reduced program declares structs: `PhantomData`, `Bar`, `BarFull`.
- The reduced program declares enums: `Option`, `Ordering`, `Foo`.
- The reduced program declares traits: `StructuralPartialEq`, `StructuralEq`, `Sized`, `PartialEq`, `Eq`, `PartialOrd`, `Ord`, `DiscriminantKind`.
- The reduced program declares type-level items: `Discriminant`.
- The reduced program declares functions: `eq`, `ne`, `assert_receiver_is_total_eq`, `partial_cmp`, `lt`, `le`, `gt`, `ge`, and 8 more.
- The reduced program declares modules: `core`, `option`, `marker`, `cmp`, `intrinsics`.

## Control Flow
- Execution-oriented structure is usually minimal: `main()` or a similarly small driver creates one reduced expression path that forces the targeted parse, expansion, or type-check decision.
- `impl` blocks or trait implementations introduce a second semantic path where the compiler must resolve associated items, bounds, or receiver types before it can validate the testcase.
- Pattern-driven control flow is central here: the compiler must build and validate match arms, range patterns, or exhaustiveness information before the test can succeed.

## Dependencies
- Crate-level configuration depends on attributes such as `feature(no_core)`, `no_core`, `feature(intrinsics, lang_items)`, which alter the available runtime, gate set, or internal compiler hooks.
- Most files deliberately depend on `#![no_core]` and hand-written stubs instead of libstd/libcore, keeping the regression isolated to the front end rather than to the shipped standard library.
- Direct module dependencies include `core`, `option`, `marker`, `cmp`, `intrinsics`. External `mod foo;` entries also make sibling fixture files part of the compile graph.
- In-file imports such as `super::marker::Sized`, `super::option::Option`, `core::cmp::{Eq, Ord, Ordering, PartialEq, PartialOrd}`, `core::marker::Sized`, `core::option::Option` define the local namespace that name resolution and trait lookup operate on.
- The dejagnu harness is a hard dependency because inline directives control flags and expected diagnostics, for example `// { dg-additional-options "-w" }`.

## Integration Points
- The testcase integrates directly with GCC Rust front-end stages: tokenization, parser construction, macro expansion, name resolution, trait/type checking, and diagnostic emission consume this reduced source in sequence.
- Its specific integration boundary is derive macro expansion against hand-written core traits and lang items, so regressions here usually mean a mismatch between one front-end subsystem and the testsuite's expected Rust behavior.
- Module declarations make integration cross file boundaries, so the test can exercise crate loading, sibling source discovery, or item visibility across compilation units.

## Risks
- Unstable feature coverage can drift when gate names, accepted syntactic forms, or staged stabilization rules change, so these tests may need coordinated updates with front-end feature policy changes.
- Because many files replace standard-library definitions with local stubs, missing lang items or small signature changes can produce secondary failures that obscure the original regression intent.

## Test/Build Signals
- Primary pass/fail signals are encoded inline through dejagnu directives such as `// { dg-additional-options "-w" }`.
- No explicit `dg-error`/`dg-warning` expectations are present, so the file mainly guards against rejection, ICEs, or phase-specific crashes.
