# Research: sources/cmake/Source/cmInstallScriptHandler.cxx

## Purpose
Implements runtime execution of generated install scripts, including optional parallel dispatch, optional instrumentation wrapping, and install-manifest collation.

## Important APIs/Data Structures
- The constructor builds `Scripts`, `Configs`, `Directories`, and `Components` from `InstallScripts.json` or falls back to `cmake_install.cmake`.
- `Install(unsigned int j, cmInstrumentation&)` runs the scripts through a libuv event loop and writes the final install manifest.
- `InstallScriptRunner` owns the process chain, captured output, and display name for one script invocation.
- `InstallScript` stores `path`, `config`, and the final command vector.

## Control Flow
Construction first decides whether `InstallScripts.json` is newer than `cmake.check_cache`. If so, it parses parallel mode, configuration expansion, and per-component/per-config script lists; otherwise it schedules the top-level install script only. `Install` optionally prepends `ctest --instrument` arguments, schedules up to `j` concurrent runners, drains the libuv loop, then merges `install_local_manifest.txt` files from all script directories into component-specific manifest files.

## Dependencies
Uses `cmInstrumentation`, `cmJSONState`, `cmGeneratedFileStream`, `cmCryptoHash`, `cmProcessOutput`, `cmUVProcessChain`, `cmUVStream`, `cmSystemTools`, JsonCpp, libuv, and `cmsys::RegularExpression`.

## Integration Points
This is the execution-side counterpart to generated install scripts. It consumes `CMakeFiles/InstallScripts.json`, works with `ctest` instrumentation, and produces the user-visible install manifest files in the build tree.

## Risks
Behavior changes based on timestamp comparison, so stale or missing `InstallScripts.json` changes execution shape. Parallel mode injects `CMAKE_INSTALL_LOCAL_ONLY=1`, making sub-install scripts responsible for their local manifests. Manifest naming hashes invalid component names, which is stable but opaque.

## Test/Build Signals
Useful signals are parallel vs. serial execution, per-config expansion when `installConfig` is empty, instrumentation argument injection, merged stdout ordering, and manifest generation for both plain and hashed component names.
