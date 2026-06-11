# Research: sources/binutils-gdb/gdb/build-id.c

Source group: `group-000286-d3fa1d908dcc`
Grouped report: `Docs/researches/groups/group-000286-d3fa1d908dcc_research.md`

## `sources/binutils-gdb/gdb/build-id.c`
- Purpose: Build-id lookup and verification for object files, separate debug files, executables, remote/sysroot paths, debuginfod, and extension-language fallback.
- Important symbols/configuration:
  - `build_id_bfd_get` extracts `bfd_build_id` from object/core BFDs.
  - `build_id_verify` warns on missing/mismatched build-ids.
  - `build_id_to_debug_bfd_1` resolves `.build-id/...` entries, following local or target paths, handling seqno suffixes, remote `stat`/`readlink`, and build-id verification.
  - `build_id_to_bfd_suffix` constructs `.build-id/xx/yyyy...` lookup paths under `debug_file_directory` and optionally `gdb_sysroot`.
  - `build_id_to_debug_bfd` and internal `build_id_to_exec_bfd` specialize by suffix.
  - `find_separate_debug_file_by_buildid` finds separate debug info for an `objfile`.
  - `find_objfile_by_build_id` searches local build-id directories first, then `debuginfod`, then extension-language hooks.
- Dependencies:
  - BFD/GDB-BFD wrappers, objfile/symfile infrastructure, debug-file-directory/sysroot globals, remote file I/O, debuginfod support, extension hooks, and inferior context for target filesystem operations.
- Integration role:
  - Centralizes all build-id-based file discovery used when matching stripped binaries, separate debug info, and missing objfiles/shared libraries.
  - Bridges local, remote, sysrooted, and service-assisted discovery paths under one verification policy.
- Risks:
  - Remote lookup behavior depends on target file I/O error semantics; the seqno loop has an arbitrary cap of 10 specifically to bound bad-remote behavior.
  - Extension-provided filenames bypass build-id re-verification by design.
  - Build-id lookups require at least 2 bytes because of the `.build-id/xx/rest` path scheme.
- Study notes:
  - The function layering matters: `build_id_to_bfd_suffix` is the path constructor; `_1` is the path resolver/opener/verifier.
  - The code distinguishes separate debug files from executable/shared-object lookup only by suffix and later search policy.
