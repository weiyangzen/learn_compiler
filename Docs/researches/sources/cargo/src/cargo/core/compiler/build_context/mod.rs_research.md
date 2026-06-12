# Research: sources/cargo/src/cargo/core/compiler/build_context/mod.rs

## Purpose
This file defines `BuildContext`, the mostly static aggregate of information required to perform a Cargo build after planning but before mutable execution begins.

## Important APIs/data structures
`BuildContext<'a, 'gctx>` is the main data structure. Important fields include `ws`, `gctx`, `profiles`, `build_config`, `packages`, `target_data`, `roots`, `unit_graph`, `unit_to_index`, `scrape_units`, and `all_kinds`. Supporting types include `DepKindSet` and its `contains` helper.

## Control flow
`BuildContext::new` receives all planned build ingredients, derives `all_kinds` from the unit graph plus requested kinds and the host kind, and returns the assembled context. Accessor methods then expose common derived data such as `rustc`, `host_triple`, `jobs`, and per-unit extra compiler args.

## Dependencies
It depends on Cargo core graph/build types including `Workspace`, `PackageSet`, `Profiles`, `BuildConfig`, `CompileKind`, `Unit`, `UnitGraph`, `UnitIndex`, `DepKind`, and target-data abstractions from the nested `target_info` module.

## Integration points
This type is the handoff point between build planning and build execution. `ops::create_bcx` is cited as the higher-level constructor, and `BuildRunner` is the mutable execution companion that consumes this context later in the pipeline.

## Risks
Because most fields are public and widely consumed, structural changes here ripple through the compiler backend quickly. The “mostly static but internally cached” design also means callers may assume immutability, so any future mutation semantics must remain non-observable.

## Test/build signals
There are no inline tests in this file, but its fields and constructors are central enough that compilation across the build subsystem strongly exercises it. The derived `all_kinds` set is a key signal for whether host/target coverage is computed correctly.
