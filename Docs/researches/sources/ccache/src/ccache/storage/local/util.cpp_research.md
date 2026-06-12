# Research: sources/ccache/src/ccache/storage/local/util.cpp

## Purpose
Provides shared traversal helpers for the fixed 16x16 local-cache directory layout and filtering logic for files stored inside cache directories.

## Important APIs/data structures
Implements `for_each_cache_subdir` in two forms, `for_each_level_1_and_2_stats_file`, and `get_cache_dir_files`. It relies on `ProgressReceiver`, `SubdirVisitor`, `SubdirProgressVisitor`, and `util::DirEntry`.

## Control flow
The traversal helpers iterate hex subdirectory indices `0..15`, optionally translating nested work into progress callbacks. `for_each_level_1_and_2_stats_file` synthesizes every L1 and L2 stats path. `get_cache_dir_files` traverses one cache directory and filters out `CACHEDIR.TAG`, `stats`, and `.nfs*`, returning only non-directory files that matter for size/count accounting.

## Dependencies
Uses directory traversal and path formatting helpers from `util`, plus `core::Error` conversion through `throw_on_error`.

## Integration points
`LocalStorage` cleanup, recount, wipe, compression-statistics, and recompression logic all depend on these helpers for consistent traversal and filtering semantics.

## Risks
The file assumes that one-character names are subdirectories and that unexpected nested directories do not exist. If layout rules change, cleanup and recount code can silently miss files or count the wrong ones.

## Test/build signals
This is low-level infrastructure code with deterministic iteration patterns, so failures would surface broadly in cleanup/statistics behavior. The explicit ignore list for temporary and metadata files reflects production experience with NFS and cache tags.
