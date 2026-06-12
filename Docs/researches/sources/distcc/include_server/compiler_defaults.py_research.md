# Research: sources/distcc/include_server/compiler_defaults.py

## Purpose
This module discovers compiler built-in system include directories and builds a symlink farm under the client root so those directories still resolve correctly after distcc rewrites include paths under a temporary server root.

## Important APIs/Data Structures
- `_RealPrefixWithinClientRoot(client_root, path)`: finds the longest real directory prefix for a path inside the mirrored client root and reports whether a symlink was encountered.
- `_MakeLinkFromMirrorToRealLocation(system_dir, client_root, system_links)`: creates symlinks under the client root that bounce back to absolute system directories.
- `_SystemSearchdirsGCC(compiler, sysroot, language, canonical_lookup)`: invokes GCC in verbose preprocessing mode and parses its built-in search path.
- `CompilerDefaults`:
  - `system_dirs_default[compiler][sysroot][language]`
  - `system_dirs_default_all`
  - `system_links`
  - `SetSystemDirsDefaults(...)`

## Control Flow
When `parse_command.ParseCommandArgs()` needs compiler defaults, it calls `CompilerDefaults.SetSystemDirsDefaults()`:
1. The method checks whether the `(compiler, sysroot, language)` tuple is already cached.
2. If not, it optionally stops the analyzer timer, runs `_SystemSearchdirsGCC()`, and parses lines between `#include <...> search starts here:` and `End of search list`.
3. Each discovered directory is canonicalized and stored in the per-compiler cache plus the aggregate `system_dirs_default_all` set.
4. `_MakeLinkFromMirrorToRealLocation()` creates or updates symlinks under `client_root` so rewritten `-I/usr/include/...` paths resolve back to the server’s real `/usr/include/...`.
5. The timer is restarted in a `finally` block.

## Dependencies
- Local module: `basics`
- Stdlib: `os`, `re`, `sys`, `shutil`, `subprocess`

## Integration Points
- `cache_basics.SetUpCaches` instantiates `CompilerDefaults` and passes its aggregate system-dir set to `SystemdirPrefixCache`.
- `parse_command.py` is the main caller; it populates angle include search paths from this module.
- `include_analyzer.py` later uses the resulting `system_links` as part of the file/link manifest sent to distcc.

## Risks
- GCC parsing is intentionally version-sensitive; the file header explicitly says the logic is only known to work for some GCC variants.
- Framework directories on Apple toolchains are ignored rather than modeled, which can under-approximate search behavior on macOS.
- The module clears most environment variables before invoking the compiler; that avoids `CPATH` contamination but can fail on installations needing more runtime environment.
- Failure to detect system directories raises `NotCoveredError`, which pushes compilation back to local preprocessing rather than degrading gracefully inside the include server.

## Test/Build Signals
- No dedicated unit test file is listed for this module.
- `parse_command_test.py` stubs `SetSystemDirsDefaults()` and its backing dictionaries, which shows this module is on the critical path of command parsing.
- Runtime correctness is indirectly signaled when include analysis correctly excludes system headers and when mirrored absolute `-I` paths remain usable on the server.
