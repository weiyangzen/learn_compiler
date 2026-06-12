# Research: sources/cargo/src/bin/cargo/commands/tree.rs

## Purpose
This file implements `cargo tree`, exposing dependency-graph visualization with configurable edge kinds, inversion, deduplication, prefixes, charsets, target filtering, and several backward-compatibility shims.

## Important APIs/data structures
Key pieces are `cli()`, `exec`, `Charset`, and `parse_edge_kinds`. Important data structures include `tree::TreeOptions`, `DisplayDepth`, `EdgeKind`, `Packages`, and the returned `(HashSet<EdgeKind>, bool, bool)` tuple from edge parsing.

## Control flow
`exec` first handles the hidden version path, then normalizes deprecated flags, parses output prefixing, target selection, edge-kind configuration, prune/invert lists, display depth, package scope, and charset settings before building `TreeOptions` and calling `tree::build_and_print`. `parse_edge_kinds` implements the more complex logic for inclusive versus `no-*` dependency-kind selection and unstable `public` edges.

## Dependencies
The file depends on `cargo::ops::tree`, dependency-kind enums from Cargo core, shell reporting for warnings, workspace package helpers, and command-prelude support for feature and target parsing.

## Integration points
This command integrates closely with Cargo’s resolver graph and visualization backend. It also preserves multiple deprecated flag migrations, making it a compatibility layer for older `cargo tree` invocations in addition to a frontend for current graph-printing logic.

## Risks
This is one of the more behavior-dense command wrappers. Edge-kind parsing, deprecated flag translation, implicit invert behavior, and the unstable `--edges public` feature all carry user-visible compatibility risk, and invalid combinations such as `-e features` with `--duplicates` are explicitly guarded.

## Test/build signals
No inline tests are present. Strong local signals include typed parsers, explicit warnings for renamed flags, and strict validation of conflicting edge-selection modes before graph construction.
