# Research: sources/cargo/src/cargo/core/compiler/unit.rs

## Purpose
This file defines `Unit`, Cargo's canonical compilation node type, plus its stable index and interning machinery. A `Unit` combines package, target, profile, compile kind, mode, features, and several build-shaping flags into the object that downstream graph construction and compiler execution operate on.

## Important APIs/data structures
- `UnitIndex(pub u64)`: compact stable identifier used for logs and serialized reports.
- `Unit`: thin `Rc` wrapper around `UnitInner`.
- `UnitInner`: the actual build-defining payload, including `pkg`, `target`, `profile`, `kind`, `mode`, `features`, `rustflags`, `rustdocflags`, `links_overrides`, `artifact`, `is_std`, `dep_hash`, `artifact_target_for_features`, and `skip_non_compile_time_dep`.
- `UnitInterner`: deduplicates equivalent `UnitInner` instances and enables pointer-based equality/hashing.
- `UnitInner` helper methods: `requires_upstream_objects`, `benefits_from_no_embed_metadata`, `is_local`, `show_warnings`.

## Control flow
This file is mostly structural rather than procedural. `UnitInterner::intern` optionally rewrites standard-library dylib targets into rlib-only targets, constructs a `UnitInner`, and hands it to `intern_inner`. `intern_inner` checks an internal `HashSet<Rc<UnitInner>>`; if an equivalent node already exists it returns that shared allocation, otherwise it stores and returns a new `Rc`.

Once interned, `Unit` equality and hashing are pointer-based rather than structural. That makes unit graph maps and sets fast, but it requires all producers to go through the interner consistently. `Deref` exposes `UnitInner` transparently to the rest of the compiler layer.

## Dependencies
- Core build-shaping types: `Package`, `Target`, `Profile`, `CompileKind`, `CompileMode`, `CompileTarget`, `CrateType`.
- Artifact marker `IsArtifact` and build-script `BuildOutput`.
- Feature and flag storage via `InternedString`, `Rc<[String]>`, and `BTreeMap<String, BuildOutput>`.

## Integration points
- Constructed primarily by `unit_dependencies` and `standard_lib` when lowering resolves into executable build nodes.
- `UnitIndex` is consumed by timing, logging, and serialized unit-graph output.
- `show_warnings`, `is_local`, and `requires_upstream_objects` directly influence compiler command construction in `mod.rs`.

## Risks
- Pointer-based equality is only sound if interning is universal; accidental construction outside the interner would break graph lookups and deduplication.
- `dep_hash` is intentionally a second-pass discriminator for otherwise-identical units, so any caller assuming fully-finalized identity before that pass is at risk.
- The build-std dylib-to-rlib rewrite is called out as a hack and hides real target declarations from later phases.

## Test/build signals
- Derived `Ord`/`Hash` on `UnitInner` plus pointer-based `Hash`/`Eq` on `Unit` make identity behavior observable in graph and cache tests.
- `fmt::Debug` includes most important fields, which is useful for snapshotting unit graph failures.
- `UnitIndex` is `serde` serializable and printed in displays, which is a visible signal in timing and unit-graph outputs.
