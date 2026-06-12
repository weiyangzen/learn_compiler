# Research: sources/cargo/crates/xtask-stale-label/src/main.rs

## Purpose
Checks whether autolabel trigger paths listed in `triagebot.toml` still exist or still match any current repository paths. It is a repository hygiene tool for issue/PR labeling automation.

## Important APIs/Data Structures
Key items are `main`, `DocumentMut` from `toml_edit`, counters for `failed` and `passed`, and the iteration over `doc["autolabel"]` table entries and their `trigger_files` arrays.

## Control Flow
`main` locates the workspace root relative to `CARGO_MANIFEST_DIR`, reads and parses `triagebot.toml`, iterates each autolabel rule, and for every configured trigger path checks either direct existence or whether any sibling entry still has that path as a prefix. Missing matches are reported to stderr, totals are summarized, and the process exits with code 1 if any stale paths are found.

## Dependencies
Uses `toml_edit` plus standard formatting, path, and process APIs.

## Integration Points
Connects repository automation config to the actual filesystem tree. The prefix check intentionally mirrors triagebot's own `starts_with` path matching behavior, which the source documents with a link to triagebot's implementation.

## Risks
The tool assumes a specific `triagebot.toml` shape and UTF-8 string values in `trigger_files`. Its existence/prefix heuristic is pragmatic, but it may still report false positives or false negatives if triagebot semantics change.

## Test/Build Signals
The stdout/stderr summary includes passed/failed counts and a `FAILED` marker when stale entries exist. A nonzero exit is the intended CI signal.
