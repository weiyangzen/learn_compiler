# Research: sources/cargo/src/cargo/util/important_paths.rs

## Purpose
This file contains small path-discovery helpers for finding Cargo manifests relative to a working directory.

## Important APIs/Data Structures
- `find_root_manifest_for_wd(cwd)` searches upward for `Cargo.toml`.
- `find_project_manifest_exact(pwd, file)` checks for a specific file directly under a directory.

## Control Flow
- `find_root_manifest_for_wd` walks ancestors using `cargo_util::paths::ancestors`, returning the first `Cargo.toml` it finds.
- While searching, it tracks whether a lowercase `cargo.toml` exists anywhere so it can emit a more helpful rename-specific error.
- `find_project_manifest_exact` is a direct existence check with a tailored error message.

## Dependencies
- Uses `CargoResult`, `cargo_util::paths`, and standard path types.

## Integration Points
- Likely used by workspace and command entry points that need manifest discovery before higher-level parsing begins.

## Risks
- The lowercase special case only recognizes `cargo.toml`; other casing mistakes are not called out specially.
- These helpers rely on filesystem existence checks only and do not validate manifest contents.

## Test/Build Signals
This file has no local tests. Its behavior is straightforward and mostly validated indirectly through manifest discovery paths elsewhere in Cargo.
