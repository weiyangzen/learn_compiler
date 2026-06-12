# Research: sources/cargo/src/bin/cargo/commands/clean.rs

## Purpose
This file implements `cargo clean` and the hidden `cargo clean gc` subcommand. It covers both target-directory cleanup and global cache garbage collection.

## Important APIs/data structures
Important APIs are `cli()`, `exec`, and `gc`. Core data structures include `CleanOptions`, `CleanContext`, `GcOpts`, `Gc`, and `GlobalCacheTracker`.

## Control flow
`exec` first dispatches to `gc` if the hidden subcommand is used; otherwise it loads the workspace, expands package selection, builds `CleanOptions`, and calls `ops::clean`. The `gc` path unstable-gates the feature, derives cache age/size policies from CLI flags or auto-GC defaults, acquires a cache lock, runs garbage collection, and prints a summary.

## Dependencies
The file depends on Cargo cache-management modules, `ops::{clean,CleanOptions}`, and manifest/workspace helpers from the command prelude. It also uses size/time parsers and package-listing utilities for CLI affordances.

## Integration points
Normal clean integrates with workspace package targeting, profiles, and explicit target directories. The GC path integrates with Cargo home caches, lock management, and cache usage tracking rather than workspace build outputs.

## Risks
Deletion logic is inherently risky because bad package/profile targeting or cache policy interpretation can remove more than intended. The hidden `gc` command is also unstable, so compatibility and user expectations are still in motion.

## Test/build signals
No inline tests are present, but the file contains strong gating and typed parsers for durations/sizes. Runtime safety relies on lock acquisition, dry-run support, and `CleanContext::display_summary` surfacing what was removed.
