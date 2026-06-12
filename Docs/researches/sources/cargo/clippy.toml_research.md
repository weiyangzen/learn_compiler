# Research: sources/cargo/clippy.toml

## Purpose
This file refines Cargo's Clippy policy beyond the workspace lint levels in `Cargo.toml`. It encodes project-specific disallowed APIs and exceptions relevant to Cargo's environment handling and portability guarantees.

## Important APIs/Data Structures
- Boolean toggles `allow-print-in-tests` and `allow-dbg-in-tests`.
- `disallowed-methods` table bans direct use of `std::env::{var,var_os,vars,vars_os}` in favor of Cargo config accessors.
- `disallowed-types` bans `std::sync::atomic::{AtomicU64,AtomicI64}` in favor of `portable_atomic` replacements.

## Control Flow
- Clippy reads this configuration when linting the workspace.
- Method and type matches trigger warnings because the root manifest elevates `disallowed_methods` and `disallowed_types` to `warn`.
- Developers can locally suppress or justify violations with `#[expect(...)]`, which several files in this subset do intentionally.

## Dependencies
- Depends on Clippy supporting the configured keys and path matching format.
- Policy references Cargo issue numbers that explain the rationale behind each ban.

## Integration Points
- Works in tandem with the workspace lint table and CI `clippy` job.
- Directly influences code in this subset, especially `build.rs`, `build-rs`, and benchmark tools that intentionally allow or expect otherwise-disallowed environment access.

## Risks
- Overly strict bans can push developers toward noisy suppression attributes if utility code genuinely needs raw environment access.
- Path-based lint config can go stale if standard-library API names or preferred replacements change.

## Test/Build Signals
- The `clippy` CI job is the enforcement mechanism.
- Warning-level enforcement becomes effectively mandatory because CI runs Clippy with `-D warnings`.
