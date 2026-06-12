# Research: sources/distcc/include_server/compress_files.py

## Purpose
This module turns an analyzed include closure into compressed `.lzo` payload files under the client root, optionally prepending `#line` directives when an include was resolved through an absolute search directory and needs its original path preserved for diagnostics on the server.

## Important APIs/Data Structures
- `CompressFiles.__init__(includepath_map, directory_map, realpath_map, mirror_path)`
- `CompressFiles.Compress(include_closure, client_root_keeper, currdir_idx)`
- `files_compressed`: a set used to avoid recompressing the same output file across builds.

## Control Flow
`Compress()` iterates over the include closure dictionary keyed by `realpath_idx`:
1. It converts each realpath index back to a canonical filename.
2. It chooses an output path:
   - `<client_root><realpath>.lzo` for relative includes
   - `<client_root><realpath>.lzo.abs` when absolute-path recovery data is present
3. If the output was not already produced, it ensures the mirrored parent directory exists by calling `mirror_path.DoPath(...)`.
4. For `.abs` files, it reconstructs one original `(searchdir_idx, includepath_idx)` pair and emits `#line 1 "<original path>"`.
5. It reads the source file, compresses `prefix + contents` through `distcc_pump_c_extensions.CompressLzo1xAlloc`, writes the result, and records the path in `files_compressed`.
6. It returns the list of output files in closure order.

## Dependencies
- Local collaborators passed in: includepath map, directory map, realpath map, `MirrorPath`
- Native dependency: `distcc_pump_c_extensions`
- Stdlib: `os`, `os.path`, `sys`

## Integration Points
- Constructed by `include_analyzer.IncludeAnalyzer._InitializeAllCaches()`.
- Called from `IncludeAnalyzer.DoCompilationCommand()` after include closure computation and before file/link manifest return.
- Relies on `MirrorPath` to materialize directories and symlinks under the client root before writing compressed outputs.

## Risks
- Errors in opening or writing files terminate the include server path through `sys.exit`, which is treated as fatal higher up.
- Only the first absolute-name alias from `include_closure[realpath_idx]` is used for the `#line` directive; the code comments admit there can be multiple aliases.
- The module assumes the LZO compression extension is present; unlike `cache_basics.py`, there is no Python fallback.

## Test/Build Signals
- No dedicated test file is listed.
- Its behavior is exercised indirectly by `include_analyzer_test.py` and `include_server.py`, which expect `.lzo` paths in returned manifests and correct generation changes under cache resets.
- A working build must provide the `distcc_pump_c_extensions` compression entry point.
