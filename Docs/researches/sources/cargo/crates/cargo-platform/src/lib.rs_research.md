# Research: sources/cargo/crates/cargo-platform/src/lib.rs

## Purpose
Provides Cargo’s public platform abstraction, combining named target triples and parsed `cfg(...)` expressions, along with matching, validation, warnings, and serde integration.

## Important APIs/Data Structures
- `Platform`: enum with `Name(String)` and `Cfg(CfgExpr)`.
- Re-exports `Cfg`, `CfgExpr`, `Ident`, `ParseError`, and `ParseErrorKind`.
- `Platform::matches`: compares a named target against a triple or evaluates a cfg expression against a cfg slice.
- `check_cfg_attributes`: warns about cfg keys unsupported for dependency selection, such as `test`, `debug_assertions`, `proc_macro`, and `feature = ...`.
- `check_cfg_keywords`: warns when non-raw identifiers collide with reserved keywords in cfg syntax.
- `validate_named_platform`: enforces allowed characters for target triples and offers a targeted error when users appear to have written malformed cfg syntax.

## Control Flow
- `FromStr for Platform` first checks for the `cfg(` ... `)` wrapper; if present, it parses the inner expression with `CfgExpr::from_str`, otherwise validates and stores the string as a named platform.
- `matches` dispatches to string equality or `CfgExpr::matches`.
- `check_cfg_attributes` and `check_cfg_keywords` recursively walk nested cfg expression trees and append warning strings into a caller-provided vector.
- Serde serialization converts a `Platform` to its string form; deserialization reads a string and reparses it through `FromStr`.

## Dependencies
- Internal modules `cfg` and `error`
- `std::fmt`, `std::path::Path`, `std::str::FromStr`
- `serde_core` traits

## Integration Points
- This is the crate root consumed by Cargo and external users of `cargo-platform`.
- Warnings are designed for Cargo manifest processing, especially `target.'cfg(...)'.dependencies`.
- Example and tests in the crate directly exercise the parsing and matching APIs.

## Risks
- Named-platform validation is intentionally conservative; unusual but valid future target naming conventions could require updates.
- Warning text embeds documentation URLs and compatibility messaging, so changing it affects downstream diagnostics and tests.
- Serde round-trips depend on string stability of `Display` implementations in the cfg module.

## Test/Build Signals
- [tests/test_cfg.rs](/home/sansha-2/Github/learn_compiler/sources/cargo/crates/cargo-platform/tests/test_cfg.rs) verifies parsing, matching, warning generation, and platform round-tripping.
- The crate’s manifest indicates docs.rs publication and semver expectations, so public API behavior here is treated as stable.
