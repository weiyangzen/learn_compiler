# Research: sources/gcc/gcc/ada/link.c

## Purpose
`link.c` is a data-only host configuration unit for GNAT link tooling. It publishes linker command-line conventions and defaults that are consumed by `gnatlink` and MLib-based tooling rather than implementing active logic.

## Important APIs/data structures
- Global configuration variables such as `__gnat_object_file_option`, `__gnat_run_path_option`, `__gnat_link_max`, `__gnat_objlist_file_supported`, `__gnat_shared_libgnat_default`, and `__gnat_default_libgcc_subdir`.
- The `SHARED` and `STATIC` selector constants encode default linkage mode for `libgnat` and `libgcc`.

## Control flow
The file is entirely compile-time controlled. Preprocessor branches select one target family (`__WIN32`, `__APPLE__`, `__linux__`, `_AIX`, `VMS`, and others), and that branch emits one set of constant definitions. There is no runtime branching or callable entry point.

## Dependencies
- Includes `auto-host.h` when built inside GCC and always includes `<string.h>`, though the file does not expose runtime string processing.
- Depends on platform macros like `HAVE_GNU_LD`, `__LP64__`, and CPU/OS defines to choose settings.

## Integration points
- Used by GNAT link/binder support to decide when to spill object lists into response files.
- Supplies the runtime-path flag form and the expected archive extension for host tool invocation.
- Influences default shared/static policy for tool-generated links.

## Risks
- Incorrect per-platform constants can silently misconfigure all links for that host.
- The conservative `__gnat_link_max` values are policy choices; too low hurts usability, too high can overflow host command-line limits.
- Because the file is table-driven by preprocessor branches, unsupported new hosts fall into generic defaults that may be wrong but still compile.

## Test/build signals
- The main signal is successful compilation for each configured host macro set.
- Behavioral validation comes indirectly from GNAT linker tests: response-file usage, rpath emission, shared/static default selection, and locating shared `libgcc` in the expected subdirectory.
