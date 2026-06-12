# Research: sources/cargo/crates/cargo-util-schemas/src/lib.rs
## Purpose
- Defines the crate-level contract for Cargo's low-level schema types and exposes the major schema domains as public modules.

## Important APIs/data structures
- Public modules are `core`, `index`, `lockfile`, `manifest`, and `messages`.
- `schema` is public only behind the `unstable-schema` feature.
- `restricted_names` remains internal, signaling that callers should use higher-level validated wrapper types instead of the raw validators.

## Control flow
- No runtime control flow is present; the file is a module map plus crate-level documentation about intended scope.
- The docs explicitly position the crate as focused on `serde`/`FromStr` parsing rather than final Cargo semantics.

## Dependencies
- Depends on the internal module tree defined under `src/`.
- Feature-gated schema support couples this crate to `schemars` only when requested.

## Integration points
- External tools can import parsing-friendly Cargo schema types from this crate without depending on Cargo's full semantic engine.
- Internal Cargo code uses this crate as the boundary between raw file/message formats and higher-level interpretation layers like metadata resolution.

## Risks
- Public-module layout is part of the crate's ecosystem-facing API; changing names or feature gates has broad downstream impact.
- The crate docs warn that parsing a schema object is not enough to derive all final Cargo semantics, so misuse by downstream consumers is a conceptual risk.

## Test/build signals
- No local tests here.
- Successful build of this file means the public module graph and feature gates are internally consistent.
