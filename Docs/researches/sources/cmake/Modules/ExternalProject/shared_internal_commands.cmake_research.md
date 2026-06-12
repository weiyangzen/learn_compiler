# Research: sources/cmake/Modules/ExternalProject/shared_internal_commands.cmake

## Purpose
This file contains the lower-level implementation machinery shared by `ExternalProject.cmake` and related consumers such as `FetchContent`. It handles argument parsing, remote URL resolution, TLS/netrc normalization, generated helper scripts, and the concrete download/update/patch step construction for multiple source-control and archive strategies.

## Important APIs/Data Structures
Important functions include `_ep_get_git_remote_url`, `_ep_resolve_git_remote`, `_ep_parse_arguments[_to_vars]`, `_ep_get_tls_*`, `_ep_get_netrc*`, `_ep_write_gitclone_script`, `_ep_write_gitupdate_script`, `_ep_write_downloadfile_script`, `_ep_write_verifyfile_script`, `_ep_write_extractfile_script`, `_ep_add_script_commands`, `_ep_add_download_command`, `_ep_add_update_command`, and `_ep_add_patch_command`. The file also defines the keyword inventory via `_ep_get_add_keywords`, which is the schema consumed by `ExternalProject_Add`.

## Control Flow
The first section provides helper logic for git remote discovery and relative-URL resolution, including policy-aware fallback for `CMP0150`. The next block parses large keyword/value lists into `_EP_*` variables and target properties without relying on `cmake_parse_arguments()` for repeated keys. After that, a series of script-writer helpers transform structured download/update parameters into standalone `.cmake` scripts using `configure_file()`. Finally, `_ep_add_download_command`, `_ep_add_update_command`, and `_ep_add_patch_command` inspect which acquisition method is active, synthesize method-specific commands or generated scripts, and call back into `ExternalProject_Add_Step` to register the corresponding build steps.

## Dependencies
The module depends on built-in CMake process execution, script generation, and file commands. It also invokes `find_package(Git)`, `find_package(CVS)`, and `find_package(Subversion)` when needed. It is tightly coupled to template files in the sibling `ExternalProject/` directory such as `gitclone.cmake.in`, `gitupdate.cmake.in`, `download.cmake.in`, and `PatchInfo.txt.in`.

## Integration Points
`ExternalProject.cmake` is the main consumer, but several functions explicitly mention `FetchContent` as a second caller. The file is therefore an internal platform layer rather than a standalone user-facing module: it turns high-level external-project declarations into concrete build-time scripts and step definitions.

## Risks
This code sits at the boundary between configure-time logic and external network/tool execution, so it absorbs many failure modes: missing SCM tools, malformed URLs, policy incompatibilities, credential handling, and generator-expression-sensitive command assembly. The repeated use of generated scripts and string-assembled command lists also makes quoting correctness a core maintenance risk.

## Test/Build Signals
Successful operation produces generated scripts in `TMP_DIR` or `STAMP_DIR`, download/update step comments identifying the active method, and policy-driven warnings or fatal errors for unsupported configurations. Git-specific behavior is especially visible through generated clone/update scripts and relative-remote resolution diagnostics.
