# Research: sources/cargo/src/cargo/ops/cargo_compile/packages.rs

## Purpose
This file defines how Cargo interprets workspace package-selection flags for compile-like commands. It converts combinations of `-p`, `--workspace`, and `--exclude` into package ID specs or concrete package lists, with support for exact package specs and glob patterns.

## Important APIs/Data Structures
- `Packages` is the core enum with four modes: `Default`, `All`, `OptOut`, and `Packages`.
- `Packages::from_flags` converts CLI-style booleans/vectors into a valid selection mode and rejects unsupported combinations like `--exclude` without `--workspace`.
- `to_package_id_specs` converts a selection into `PackageIdSpec` values suitable for resolver input.
- `get_packages` resolves the same selection into actual `Package` references from the workspace.
- `needs_spec_flag` tells higher layers whether user-facing diagnostics should demand `-p` for disambiguation.
- Helpers `emit_package_not_found`, `emit_pattern_not_found`, `emit_packages_not_found_within_workspace`, `opt_patterns_and_ids`, `match_patterns`, and `build_glob` implement error handling and glob parsing.

## Control Flow
The file treats package selection as a small state machine. `from_flags` first chooses the semantic mode. Later, `to_package_id_specs` and `get_packages` apply that mode to a concrete workspace.

`Default` selects workspace default members. `All` validates any explicitly named packages against workspace members and then selects all members. `OptOut` starts from all members and removes packages matching either parsed `PackageIdSpec`s or glob patterns. `Packages` selects explicit matches; if the vector is empty, it falls back to the workspace current package.

Pattern/spec parsing is centralized in `opt_patterns_and_ids`. Each token is parsed as a `PackageIdSpec` first; if that fails and the string looks like a glob, it becomes a `glob::Pattern`; otherwise the parse error is returned. Matching then walks workspace members, consuming matched IDs and marking matched patterns so later error reporting can identify leftovers.

The file distinguishes hard errors from warnings depending on the call site. `to_package_id_specs` emits warnings for unmatched opt-out patterns/specs, while `get_packages` tends to hard error. Both paths also handle the empty-result cases, including special messaging for a virtual workspace with no members.

## Dependencies
- Uses `Workspace`, `Package`, `PackageIdSpec`, and `PackageIdSpecQuery` from Cargo core.
- Uses the restricted-name helper to detect glob patterns and the `glob` crate for actual pattern compilation/matching.
- Uses shell warnings and anyhow error propagation for CLI-facing diagnostics.

## Integration Points
- `CompileOptions.spec` uses this enum directly, and `cargo_compile/mod.rs` calls `to_package_id_specs` before dependency resolution.
- `UnitGenerator` and other higher layers use `get_packages` and `needs_spec_flag` for target-selection diagnostics.
- Package selection semantics here shape nearly every compile-like subcommand in Cargo.

## Risks
- Matching behavior merges exact package-spec parsing and glob patterns. Ambiguity is resolved by trying `PackageIdSpec` first, so callers must understand that some strings that look pattern-like may parse as package specs instead.
- Warning-vs-error behavior differs between helper paths; consumers need to choose the right API or they may silently continue after unmatched exclusions.
- Empty `Packages::Packages(vec![])` means "current package", not "no packages", which is subtle but relied on by callers.

## Test/Build Signals
- Observable signals are mostly deterministic diagnostics: invalid flag combinations, unmatched package names, unmatched glob patterns, and empty-workspace errors.
- Successful selections are stable because outputs are derived directly from workspace member iteration and sorted sets for diagnostics.
- No inline tests are present in the file; correctness is likely covered through workspace/package-selection integration tests across compile subcommands.
