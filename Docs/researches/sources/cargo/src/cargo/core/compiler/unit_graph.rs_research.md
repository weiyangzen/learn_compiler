# Research: sources/cargo/src/cargo/core/compiler/unit_graph.rs

## Purpose
This file defines the in-memory `UnitGraph` edge shape and serializes it for Cargo's unstable `--unit-graph` output. It is the outward-facing representation of the compilation graph built by `unit_dependencies.rs`.

## Important APIs/data structures
- `type UnitGraph = HashMap<Unit, Vec<UnitDep>>`.
- `UnitDep`: edge record containing the dependency `Unit`, `unit_for`, extern crate name, manifest dependency name, visibility and prelude flags, and unhashed bookkeeping for originating manifest dependencies.
- `emit_serialized_unit_graph(...)`: public JSON emission entry point.
- Serialization-only structs: `SerializedUnitGraph`, `SerializedUnit`, `SerializedUnitDep`.

## Control flow
`emit_serialized_unit_graph` collects all graph entries into a vector, sorts them, assigns each `Unit` a stable index, derives root indices from the provided root unit slice, and maps every `Unit` plus its dependency edges into serialization-friendly structs. On nightly-enabled builds it includes `public`, `noprelude`, and `nounused` on edges; otherwise those fields are omitted. The final payload is printed through `gctx.shell().print_json`.

## Dependencies
- `Unit`, `CompileKind`, `CompileMode`, `Target`, `Profile`, `UnitFor`.
- Package identifiers through `PackageIdSpec`.
- `GlobalContext` for JSON output and `InternedString` for crate names.

## Integration points
- Consumes the `UnitGraph` created by `unit_dependencies`.
- Exposes compilation planning information to external tooling or debugging workflows via stdout JSON.
- Preserves `is_std` in serialized units, which lets consumers distinguish build-std nodes from ordinary dependencies.

## Risks
- The edge structure intentionally omits `unit_for` from serialized dependencies because it is considered too internal; external tools cannot fully reconstruct some planning semantics from the JSON alone.
- Serialization order stability depends on the sort order of `Unit`, so any change to unit ordering semantics affects output diffs.
- Some edge fields are nightly-only, so downstream parsers must tolerate absent keys on stable-compatible runs.

## Test/build signals
- `VERSION: u32 = 1` is the explicit schema version signal.
- `serde` output shape is compact and deterministic enough for golden-file tests.
- Root indices and dependency indices provide an observable consistency check between graph construction and serialization.
