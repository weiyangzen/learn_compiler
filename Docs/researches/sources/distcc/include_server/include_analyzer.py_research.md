# Research: sources/distcc/include_server/include_analyzer.py

## Purpose
This file defines the base include analyzer skeleton. It owns the shared caches, path-mirroring, file parsing, compression, cache-reset handling, and the top-level workflow that converts a compile command into a manifest of compressed files, symlinks, and forced directories.

## Important APIs/Data Structures
- `IncludeAnalyzer.__init__(client_root_keeper, stat_reset_triggers={})`
- `_InitializeAllCaches()`: wires all cache modules and helper objects.
- `_ProcessFileFromCommandLine(fpath, currdir, kind, search_list)`: resolves a translation unit or forced include from argv.
- `ProcessCompilationCommand(currdir, parsed_command)`: computes the total include closure for one parsed compile request.
- `DoStatResetTriggers()`: invalidates stat-dependent state when watched paths change.
- `DoCompilationCommand(cmd, currdir, client_root_keeper)`: end-to-end driver used by the include server.
- `_ForceDirectoriesToExist()`: emits synthetic filenames used to force server-side directory creation.
- `RunAlgorithm(...)`: abstract hook implemented by subclasses.
- `ClearStatCaches()`: rotates the client-root generation and rebuilds caches.

## Control Flow
The normal request path is `DoCompilationCommand()`:
1. Reset state, evaluate stat reset triggers from the include server’s original cwd, then `chdir()` into the client cwd.
2. Parse the command through `parse_command.ParseCommandArgs(...)`.
3. Call `ProcessCompilationCommand()` to:
   - store parsed search-path state,
   - process command-line `-include` files,
   - process the translation unit,
   - delegate recursive dependency discovery to `RunAlgorithm()`.
4. Cancel the timer before compression and filesystem-heavy postprocessing.
5. Gather `system_links`, mirrored symlinks, and compressed files.
6. Optionally add forced-directory sentinels.
7. Optionally verify against exact preprocessor dependencies and/or write `.d_approx` and `.d_exact` files.
8. Return the final list of files and links for distcc transport.

## Dependencies
- Local modules: `basics`, `macro_eval`, `parse_file`, `parse_command`, `statistics`, `cache_basics`, `mirror_path`, `compress_files`, `include_server`
- Stdlib: `os`, `glob`

## Integration Points
- `include_analyzer_memoizing_node.py` subclasses this base and provides the recursive graph algorithm in `RunAlgorithm()`.
- `include_server.py` creates an analyzer instance and calls `DoCompilationCommand()` per socket request.
- `parse_file.py`, `mirror_path.py`, `compress_files.py`, and `compiler_defaults.py` are all instantiated here and kept alive across compilations.

## Risks
- The analyzer is stateful across requests; correctness depends on explicit invalidation when macros or filesystem state change.
- `DoCompilationCommand()` mutates process cwd twice, so misuse in non-server contexts can leak global process state.
- Verification mode shells out to the real preprocessor and can turn approximations into hard failures if the closure misses a non-system header.
- `RunAlgorithm()` is abstract; direct use of this base class for actual compilation analysis will fail.

## Test/Build Signals
- `include_analyzer_test.py` is the main integration signal, covering recursive includes, computed includes, `#include_next`, symlink farms, absolute-include handling, and stat-reset-trigger generation changes.
- `parse_file_test.py` instantiates the base class but only exercises parser-adjacent setup, not `RunAlgorithm()`.
- `include_server_test.py` reaches this module indirectly through the server request handler and validates some failure propagation paths.
