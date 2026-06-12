# Research: sources/cargo/src/cargo/ops/registry/search.rs

## Purpose
This file implements `cargo search`. It queries a registry search API and renders compact terminal output with aligned package/version lines and truncated descriptions.

## Important APIs/Data Structures
- `search(query, gctx, reg_or_index, limit)`: only public function.
- `RegistryOrIndex` and shared registry helpers for source/client selection.
- Styling helpers from `crate::util::style`, especially `LITERAL` and `GOOD`.

## Control Flow
- Resolve source IDs for the target registry.
- Build a registry client without forcing index refresh or auth.
- Execute `registry.search(query, limit)` and attach context on failure.
- Format each result as `name = "version"` and compute a margin for aligned description text.
- Truncate descriptions to fit a roughly fixed line width budget after alignment.
- Highlight occurrences of the raw query string in the output.
- Print an overflow hint when total matches exceed the current limit, with a crates.io URL when the hard search limit has been hit on crates.io.
- If any results were found, print a note suggesting `cargo info`.

## Dependencies
- Uses the shared registry client factory from `ops::registry`.
- Uses `truncate_with_ellipsis` and terminal style helpers.
- Uses `url::Url` only for the crates.io “see more” link.

## Integration Points
- Forms a natural UX chain with `cargo info`; this file explicitly suggests the next command.
- Shares registry-selection semantics with the rest of registry operations.

## Risks
- Query highlighting is a simple string split, so it is case-sensitive and formatting-oriented rather than semantic.
- Output width is heuristic; extremely long names or descriptions can still produce uneven presentation.
- Search behavior depends entirely on registry API result ordering and total-count semantics.

## Test/Build Signals
- The visible signals are aligned lines, overflow messages, highlighted query fragments, and the final note.
- Crates.io-specific URL generation is a distinct branch worth validating separately from alternate-registry behavior.
