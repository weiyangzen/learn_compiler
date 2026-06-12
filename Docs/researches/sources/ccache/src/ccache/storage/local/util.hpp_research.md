# Research: sources/ccache/src/ccache/storage/local/util.hpp

## Purpose
Declares reusable traversal and progress-reporting helpers for the local cache directory tree.

## Important APIs/data structures
Defines `ProgressReceiver`, `SubdirVisitor`, `SubdirProgressVisitor`, `for_each_cache_subdir`, `for_each_level_1_and_2_stats_file`, and `get_cache_dir_files`.

## Control flow
The interface shows two patterns: simple hex-subdirectory iteration and nested iteration with progress callbacks. The file-listing API formalizes which entries count as cache files and which metadata names should be ignored.

## Dependencies
Depends on `util::DirEntry`, `std::filesystem`, and functional/vector utilities.

## Integration points
This header is pulled into `LocalStorage`, so any code that needs consistent cache-layout iteration uses it instead of open-coding path loops.

## Risks
The traversal contract is layout-specific. Any future change to cache directory naming or metadata files has to update this interface and all callers together.

## Test/build signals
The comments explicitly document assumptions and ignored filenames, which is a strong signal that these semantics are intentionally shared and should be validated through cache cleanup/statistics scenarios.
