# Research: sources/cmake/Modules/ExternalData.cmake

## Purpose
`ExternalData.cmake` lets projects reference large or externally stored test/data assets through `DATA{...}` placeholders instead of checking the real payloads into the source tree. It expands those placeholders to materialized local paths and creates custom commands to fetch, verify, and expose the backing objects.

## Important APIs/Data Structures
The public entry points are `ExternalData_add_test`, `ExternalData_add_target`, and `ExternalData_expand_arguments`. Core internal data structures are global properties `_ExternalData_<target>_LOCAL` and `_ExternalData_<target>_FETCH`, which accumulate materialization work discovered during argument expansion. Other important state includes `ExternalData_URL_TEMPLATES`, `ExternalData_OBJECT_STORES`, `ExternalData_BINARY_ROOT`, `ExternalData_SOURCE_ROOT`, `ExternalData_LINK_MODE`, `ExternalData_STATE_ROOT`, the supported hash regex tables, and script-mode variables such as `ExternalData_ACTION`, `file`, `name`, `exts`, and `stamp_file`.

## Control Flow
The module has two major phases. During configure time, `ExternalData_expand_arguments` scans each argument for `DATA{...}` fragments, routes them through `_ExternalData_arg`, and records either local-copy or remote-fetch work in global properties. `_ExternalData_arg` handles single files, file series, associated files, and directory references, translating source-tree paths into build-tree materialization paths while validating hash-link conventions. Later, `ExternalData_add_target` converts the recorded work into `add_custom_command()` rules and a driving custom target. In script mode, triggered by those custom commands, the bottom half of the file either links/copies local files or fetches hashed objects from object stores and URL templates, verifies hashes, materializes the requested file via hardlink/symlink/copy, and updates a hash stamp atomically.

## Dependencies
The module depends only on core CMake language features and built-in commands such as `file(DOWNLOAD)`, `file(CREATE_LINK)`, `configure_file`, and `add_custom_command`. It also optionally depends on user-provided custom fetch scripts referenced through `ExternalDataCustomScript://...` URL templates.

## Integration Points
It integrates tightly with testing by wrapping `add_test` in `ExternalData_add_test`. Projects also call `ExternalData_add_target` once after all `DATA{}` references are known to create a build target that materializes the required content. Because the module self-invokes in script mode via `cmake -P <this file>`, it is both a configure-time library and a build-time worker script.

## Risks
This module carries nontrivial state across configuration using global properties, so repeated or cross-directory use can be subtle. Path validation is strict: referenced files must remain under `ExternalData_SOURCE_ROOT`, and `ExternalData_STATE_ROOT` must align with `ExternalData_BINARY_ROOT`. Download robustness depends on remote content-addressed stores and correct hashes, and the link-mode logic is platform-sensitive. The module also uses atomic rename and optional symlink/hardlink behavior, which can behave differently on network filesystems or restricted Windows environments.

## Test/Build Signals
Configuration-time signals include author warnings for missing original files, fatal errors for malformed `DATA{}` options, and generated custom commands under the named external-data target. Build-time signals include `Generating <file>` comments, `Found object:` or `Fetching` status messages, explicit hash-verification failures, and `-hash-stamp` files that record the currently materialized object.
