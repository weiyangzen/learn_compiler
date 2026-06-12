# Research: sources/cargo/crates/rustfix/src/replace.rs

## Purpose
Provides the byte-level replacement engine used by `CodeFix`. It supports cheap staged edits, conflict detection, rollback, checkpointing, and final materialization without mutating the original buffer in place.

## Important APIs/Data Structures
`Data` owns the original `Vec<u8>` plus an ordered `parts: Vec<Span>`. `Span` records a replacement `range`, replacement `data`, and whether that edit is `committed`. Key methods are `new`, `replace_range`, `commit`, `restore`, and `to_vec`.

## Control Flow
`replace_range` validates range ordering and bounds, finds the insertion point with `partition_point`, rejects overlaps or duplicate pure inserts, and records a provisional `Span`. `commit` marks all current spans durable, `restore` drops only uncommitted ones, and `to_vec` merges original bytes with sorted spans to produce the rewritten buffer.

## Dependencies
Uses `std::ops::Range`, `std::rc::Rc<[u8]>` to share replacement payloads cheaply, and the crate's `Error` type for conflict/bounds reporting. Tests use `proptest`.

## Integration Points
`lib.rs` wraps `Data` in `CodeFix` to provide higher-level suggestion semantics. The engine's commit/restore behavior is what lets `CodeFix::apply` treat each suggestion or solution as an atomic batch.

## Risks
Correctness depends on keeping `parts` sorted exactly as expected; the implementation defends this with `debug_assert!` but not a runtime check in release mode. Insert-vs-replace ordering at equal start positions is subtle and central to avoiding ambiguous overlaps.

## Test/Build Signals
This file carries the densest direct coverage in the crate: unit tests for inserts, replacements, duplicate edits, invalid ranges, and commit/restore semantics, plus proptests for roundtrip behavior and randomized replacement inputs. The regression corpus in `proptest-regressions/replace.txt` supplements those generators.
