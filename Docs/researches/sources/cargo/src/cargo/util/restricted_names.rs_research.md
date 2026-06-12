# Research: sources/cargo/src/cargo/util/restricted_names.rs

## Purpose
This file holds small validation helpers for names that are problematic as crate/package/artifact identifiers or filesystem paths.

## Important APIs/Data Structures
- `is_non_ascii_name`
- `is_keyword`
- `is_windows_reserved`
- `is_conflicting_artifact_name`
- `is_windows_reserved_path`
- `is_glob_pattern`

## Control Flow
- Each helper is a direct membership or string-scan check.
- `is_windows_reserved_path` iterates all path components, strips file extensions, and checks the stem against Windows reserved device names.
- `is_glob_pattern` checks for common wildcard metacharacters.

## Dependencies
- Uses only `std::path::Path`.

## Integration Points
- Likely consumed by package creation, manifest validation, and artifact naming logic.

## Risks
- The keyword and reserved-name lists are hand-maintained snapshots.
- `is_windows_reserved_path` only checks text components that round-trip through `to_str()`.

## Test/Build Signals
This file has no local tests. The logic is straightforward but policy-sensitive.
