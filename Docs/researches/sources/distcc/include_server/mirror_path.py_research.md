# Research: sources/distcc/include_server/mirror_path.py

## Purpose
This module incrementally mirrors the directory and symlink structure needed for remote preprocessing under the client root. It reproduces only the path components that are actually traversed while resolving includes, and it records extra directories that must exist to preserve `..` semantics.

## Important APIs/Data Structures
- `MirrorPath.__init__(simple_build_stat, canonical_path, realpath_map, systemdir_prefix_cache)`
- `Links()`: returns mirrored symlink paths.
- `MustExistDirs()`: returns directories that must be created on the server side.
- `DoPath(filepath, current_dir_idx, root)`: main mirroring routine.
- Internal state:
  - `links`
  - `link_stat`
  - `must_exist_dirs`

## Control Flow
`DoPath()` walks backward from a target path toward `/`:
1. It exits early if `(filepath, current_dir_idx)` has already been processed.
2. It splits the current suffix from its prefix and canonicalizes the prefix.
3. It ensures the mirrored canonical prefix exists under `root`, unless the prefix lies under a compiler-default system directory that is assumed to already exist on the server.
4. When a non-system prefix has to be created, it records that directory in `must_exist_dirs` and creates it on disk.
5. If the current path component is a symlink, it creates a mirrored symlink whose target is the canonicalized target of the original link.
6. It repeats on the prefix until reaching the root or an already mirrored segment.

## Dependencies
- Local module: `cache_basics`
- Stdlib: `os`, `os.path`

## Integration Points
- Constructed by `include_analyzer.IncludeAnalyzer._InitializeAllCaches()`.
- Called before compressing files and when command-line roots are processed so the client root mirrors enough structure for distccd preprocessing.
- Its `Links()` and `MustExistDirs()` outputs are appended to the manifest in `IncludeAnalyzer.DoCompilationCommand()`.

## Risks
- The module canonicalizes symlink targets, so mirrored links point at resolved absolute paths rather than preserving the original relative link text; that is intentional but changes exact link shape.
- It mutates the filesystem during analysis, which is why `include_server.py` comments on SIGALRM interactions and potential I/O interruption risks.
- Correctness depends on `SystemdirPrefixCache` being filled with compiler-default directories; otherwise unnecessary directories may be mirrored or required directories may be skipped.

## Test/Build Signals
- `mirror_path_test.py` directly verifies directory creation, symlink replication, and idempotent behavior through a mocked filesystem model.
- `include_analyzer_test.py` indirectly validates `MustExistDirs()` behavior via forced-directory manifests and complex `..` include scenarios.
