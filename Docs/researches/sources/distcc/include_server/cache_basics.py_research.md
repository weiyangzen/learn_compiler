# Research: sources/distcc/include_server/cache_basics.py

## Purpose
This module provides the low-level cache and indexing machinery that makes include analysis fast enough to be practical. Its main job is to replace repeated string joins, repeated `stat` calls, repeated `realpath` calls, and repeated prefix checks with indexed lookups and memoized results.

## Important APIs/Data Structures
- `CanonicalPath`: memoizes canonicalized realpaths through `Canonicalize(filepath)`.
- `DirnameCache`: maps `(currdir_idx, searchdir_idx, includepath_idx)` to `(dir_idx, dir_realpath_idx)`.
- `SystemdirPrefixCache`: caches whether a canonical path sits under a compiler-default system include directory.
- `MapToIndex` and specializations:
  - `DirectoryMapToIndex`
  - `RelpathMapToIndex`
  - `CanonicalMapToIndex`
- `RetrieveDirectoriesExceptSys(...)`: strips system directories from a directory index list.
- `SimpleBuildStat`: string-keyed existence cache.
- `BuildStatCache`: core indexed resolution cache; `Resolve(...)` returns either `(None, None)` or `((searchdir_idx, includepath_idx), realpath_idx)`.
- `SetUpCaches`: constructs and wires the full cache set for an include analyzer instance.

## Control Flow
The module first selects fast filesystem primitives from `distcc_pump_c_extensions` when available, otherwise falling back to Python implementations. During analysis:
1. Search directories, include paths, current directories, and realpaths are interned into integer spaces.
2. `BuildStatCache.Resolve()` searches a candidate include through an optional leading directory and a search list.
3. For each candidate search directory, it first checks the cached tri-level arrays; cache hits return quickly, especially negative hits.
4. Misses perform `_OsPathIsFile`, store either `True` plus canonical realpath or `False`, and then return.
5. Higher-level analyzers use `DirnameCache`, `SystemdirPrefixCache`, and the map types to avoid repeated path parsing and repeated system-header filtering.

## Dependencies
- Local modules: `basics`, `statistics`, `compiler_defaults`
- Optional native dependency: `distcc_pump_c_extensions`
- Stdlib: `os`, `os.path`, `sys`

## Integration Points
- `include_analyzer.py` uses `SetUpCaches` to initialize the analyzer state.
- `parse_command.py` depends on the directory and path index types.
- `mirror_path.py` uses `SimpleBuildStat`, `CanonicalPath`, `CanonicalMapToIndex`, and `SystemdirPrefixCache`.
- `macro_eval.py` and the memoizing analyzer rely on `BuildStatCache.Resolve()`.
- `compiler_defaults.CompilerDefaults` is instantiated here so system-directory state is shared with `SystemdirPrefixCache`.

## Risks
- `BuildStatCache.Resolve()` assumes `os.getcwd()` matches the indexed current directory; violating that precondition can corrupt behavior or trigger assertions.
- The fixed array-growth strategy around `DIR_ARRAY_SIZE` is hand-optimized and easy to break if index patterns change.
- Absolute include paths are intentionally rejected or ignored depending on `basics.opt_unsafe_absolute_includes`, which trades correctness for survivability.
- Fallback `os.path.realpath` handling contains legacy workarounds for Python 2.4 quirks; that code path is obscure and lightly signaled by comments rather than dedicated tests.

## Test/Build Signals
- The module states it is mainly tested through regression tests of dependents rather than direct unit tests.
- Strong coverage appears indirectly in:
  - `parse_command_test.py` through map/index behavior and system-dir filtering
  - `mirror_path_test.py` through `SetUpCaches` products
  - `include_analyzer_test.py` through `BuildStatCache.Resolve()` and cache reset behavior
  - `include_server_test.py` via assertion failures when cached cwd invariants are violated
- Successful builds benefit from the C extension but do not require it; functionality degrades to slower Python paths if the import fails.
