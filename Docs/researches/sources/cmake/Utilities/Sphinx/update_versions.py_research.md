# Research: sources/cmake/Utilities/Sphinx/update_versions.py

## Purpose
This maintenance script retrofits `.. versionadded::` directives into Help `.rst` files and module documentation comments by mining Git history. It is intended for repository maintenance rather than runtime documentation builds.

## Important APIs/Data Structures
- `tag_re` filters acceptable version tags and `path_re` restricts the operated file set to selected `Help/` and `Modules/` paths.
- Git helper functions `git_root()`, `git_tags()`, and `git_list_tree(ref)` provide the repository metadata used to build a file-to-version map.
- `make_version_map()` produces the key data structure: a mapping from repository paths to the first CMake version where each file appears, with `None` meaning no directive should be added because the file predates the baseline.
- `stamp_re`, `stamp_pattern_add`, and `stamp_pattern_remove` define the byte-level rewrite used by `update_file()`.

## Control Flow
- The script parses CLI options for overwrite behavior, baseline tag, since tag, and next-version override.
- At runtime it discovers the Git root, derives the default next version from `Source/CMakeVersion.cmake` if necessary, then walks tags in descending semantic order to decide when each documentation file first appeared.
- `update_repo()` iterates that version map and asks `update_file()` to replace or preserve the first matching title/underline block stamp using a regex substitution on raw bytes.
- Any Git subprocess failure is caught in `main()` and reported as a command plus return code rather than crashing with a traceback.

## Dependencies
- The script depends on Git CLI availability and on being run somewhere inside a Git checkout containing the full relevant tag history.
- Its rewrite logic assumes a documentation title layout that matches `stamp_re`, including reStructuredText headings or module comment blocks in the expected format.

## Integration Points
- The script integrates repository history with documentation source maintenance; it is not part of the normal Sphinx build pipeline.
- Its `cmake_version()` helper is tightly coupled to the `set(CMake_VERSION_...)` structure in `Source/CMakeVersion.cmake`.

## Risks
- History-sensitive behavior means shallow clones, retagging, or unusual tag naming can produce wrong version annotations.
- The regex rewrite operates once per file and can miss unconventional heading layouts or preserve stale directives unless `--overwrite` is used.
- Because the script edits files in place, a mistaken baseline or since tag can produce large-scale documentation churn quickly.

## Test/Build Signals
- Its stdout summary of `Version <x> for <path>` and the final updated file count are the immediate execution signals.
- A follow-up Sphinx build is the practical validation that inserted directives land in syntactically valid locations.
