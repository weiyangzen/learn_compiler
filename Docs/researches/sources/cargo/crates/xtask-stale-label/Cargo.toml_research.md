# Research: sources/cargo/crates/xtask-stale-label/Cargo.toml

## Purpose
Defines the internal `xtask-stale-label` utility that validates autolabel path entries in `triagebot.toml`.

## Important APIs/Data Structures
The manifest is intentionally small and depends only on `toml_edit`, which matches the source's focus on parsing and inspecting repository configuration.

## Control Flow
Build-time flow compiles a non-published CLI with standard library plus TOML parsing support.

## Dependencies
Depends on `toml_edit` and workspace lint configuration.

## Integration Points
This xtask exists to keep repository automation configuration consistent with the actual filesystem layout.

## Risks
Low manifest complexity means runtime assumptions in the source are the main risk, especially around TOML structure and workspace paths.

## Test/Build Signals
Internal-tool status is signaled by `publish = false`. The single dependency indicates focused scope.
