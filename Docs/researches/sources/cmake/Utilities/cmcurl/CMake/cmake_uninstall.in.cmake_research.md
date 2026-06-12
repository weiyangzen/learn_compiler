# Research: sources/cmake/Utilities/cmcurl/CMake/cmake_uninstall.in.cmake

## Purpose
This template generates a standalone CMake script that removes files previously installed by curl, based on the install manifest emitted during `cmake --install`.

## Important APIs/data structures
- `@CMAKE_CURRENT_BINARY_DIR@` and `@CMAKE_INSTALL_PREFIX@`: substituted by `configure_file()` when the uninstall script is generated.
- `install_manifest.txt`: newline-delimited list of installed files used as the authoritative uninstall input.
- `_files`: semicolon-separated list of install paths derived from the manifest.
- `execute_process(COMMAND "@CMAKE_COMMAND@" -E rm -f ...)`: deletion primitive used for each installed path.

## Control flow
The script first checks that `install_manifest.txt` exists in the configured binary directory and stops with `FATAL_ERROR` if it does not. It initializes `CMAKE_INSTALL_PREFIX` from the configured value if the caller did not define one, then prints the prefix.

Next it reads the manifest, converts newline separators to a CMake list, and iterates each path. For each entry it logs an uninstall message, checks whether the resolved path under `$ENV{DESTDIR}` exists or is a symlink, and removes it with `cmake -E rm -f`. Any non-zero deletion result aborts the script; missing files are reported but not treated as fatal.

## Dependencies
- Configured by `configure_file()` from `CMakeLists.txt`.
- Depends on `install_manifest.txt` being present and accurate.
- Uses `DESTDIR` environment semantics for staged installations.
- Requires the configured `@CMAKE_COMMAND@` executable.

## Integration points
- The template is consumed by [sources/cmake/Utilities/cmcurl/CMakeLists.txt](/home/sansha-2/Github/learn_compiler/sources/cmake/Utilities/cmcurl/CMakeLists.txt:2646), which configures it into `CMake/cmake_uninstall.cmake` and wraps it in a `curl_uninstall` custom target.
- In the embedded `cmcurl` path, [CMakeLists.txt](/home/sansha-2/Github/learn_compiler/sources/cmake/Utilities/cmcurl/CMakeLists.txt:2137) executes an early `return()`, so this uninstall generation is not reached unless that short-circuit is removed and the upstream install logic is allowed to run.

## Risks
- It trusts `install_manifest.txt` completely; a stale or corrupted manifest can lead to incomplete uninstall or removal of unintended files listed there.
- The script does not attempt directory cleanup, so empty directories may remain after uninstall.
- Logging `CMAKE_INSTALL_PREFIX` without `STATUS` formatting produces plain output and may be unexpected in scripted use.
- Because removal is forced with `rm -f`, permission or path issues are only visible through the final result code, not detailed stderr output.

## Test/build signals
- Fails immediately if the manifest is missing, which is a strong signal that install and uninstall steps are out of sync.
- Emits `STATUS` lines for each uninstall action and for missing files, providing straightforward uninstall traceability.
- Presence of the `curl_uninstall` target in a build would indicate that the post-`return()` packaging section of `CMakeLists.txt` was active.
