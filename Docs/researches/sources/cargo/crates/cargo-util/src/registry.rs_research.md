# Research: sources/cargo/crates/cargo-util/src/registry.rs

## Purpose
Encodes Cargo/crates.io registry index sharding rules by converting a dependency name into its on-disk index path prefix or full path.

## Important APIs/data structures
- `make_dep_path(dep_name, prefix_only) -> String`: handles the 1-, 2-, 3-, and 4+-character path layout used by Cargo registries.

## Control flow
- Chooses whether to append `/<name>` based on `prefix_only`.
- Switches on `dep_name.len()`:
  - `1` => `1[/name]`
  - `2` => `2[/name]`
  - `3` => `3/<first>[/name]`
  - `>=4` => `<first2>/<next2>[/name]`

## Dependencies
- Pure std/string formatting.

## Integration points
- Aligns Cargo's local registry index layout with the crates.io index convention.
- Doc comment explicitly notes callers should lowercase names before using it for actual index files.

## Risks
- Function does not normalize case itself; incorrect caller casing can point at the wrong shard.
- Uses byte slicing by fixed offsets, so it assumes ASCII-compatible crate names as provided by Cargo naming rules.

## Test/build signals
- Inline tests cover both `prefix_only` and full-path variants with mixed-case examples.
