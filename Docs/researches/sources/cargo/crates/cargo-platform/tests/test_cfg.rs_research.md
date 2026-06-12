# Research: sources/cargo/crates/cargo-platform/tests/test_cfg.rs

## Purpose
Provides focused regression coverage for cfg parsing, platform parsing, expression evaluation, round-tripping, and warning generation in `cargo-platform`.

## Important APIs/Data Structures
- Macro `c!` constructs `Cfg` values with or without raw identifiers.
- Macro `e!` constructs `CfgExpr` trees (`any`, `all`, `not`, booleans, and values).
- Helpers `good` and `bad` centralize parse-success and parse-failure assertions for any `FromStr` type.

## Control Flow
- `cfg_syntax` and `cfg_expr` assert successful parsing across spacing, raw identifiers, string values, booleans, and nested combinators.
- `cfg_syntax_bad` and `cfg_expr_bad` assert key error-message fragments for malformed input and trailing tokens.
- `cfg_matches` checks evaluation semantics for presence, absence, negation, conjunction/disjunction, and raw identifier equivalence.
- `bad_target_name` verifies `Platform` emits targeted invalid-target diagnostics.
- `round_trip_platform` parses, formats, reparses, and compares representative platform strings.
- `check_cfg_attributes` uses helper functions `ok` and `warn` to confirm warning generation for unsupported dependency-selection cfg values.

## Dependencies
- `cargo_platform::{Cfg, CfgExpr, Ident, Platform}`
- `std::fmt`
- `std::str::FromStr`

## Integration Points
- Directly validates behavior implemented in [src/cfg.rs](/home/sansha-2/Github/learn_compiler/sources/cargo/crates/cargo-platform/src/cfg.rs), [src/error.rs](/home/sansha-2/Github/learn_compiler/sources/cargo/crates/cargo-platform/src/error.rs), and [src/lib.rs](/home/sansha-2/Github/learn_compiler/sources/cargo/crates/cargo-platform/src/lib.rs).
- The warning tests encode Cargo policy for what cfg selectors are accepted in dependency tables.

## Risks
- Many assertions match substrings of human-readable error messages, so harmless wording changes can break tests.
- Macro-generated expected ASTs are concise but require familiarity with the crate’s semantics to maintain.

## Test/Build Signals
- This file is the primary quality gate for the crate’s parsing and matching logic.
- Coverage includes success cases, failure cases, and diagnostic output, giving strong signal against parser regressions.
