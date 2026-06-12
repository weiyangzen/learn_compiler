# Research: sources/gcc/gcc/collect2.cc

## Purpose
`collect2.cc` is GCC's linker wrapper for collecting constructor/destructor metadata, orchestrating optional export-list generation on AIX, and integrating LTO relink flows around the real linker. It discovers the actual linker-side tools (`ld`, `nm`, `strip`, optionally `ldd`, `dsymutil`, `lto-wrapper`), performs one or two linker passes as needed, scans object outputs for special symbols, synthesizes a glue C file containing init/fini dispatch code, and then completes the final link.

## Important APIs/data structures
- Core lists:
  - `struct id` and `struct head` store collected constructor, destructor, export, library, and frame-table symbol names.
  - `struct lto_object` and `struct lto_object_list` track command-line object files that actually contain LTO sections.
- Major global state includes `constructors`, `destructors`, `frame_tables`, `output_file`, `c_file`, `o_file`, `nm_file_name`, `strip_file_name`, `c_file_name`, `may_unlink_output_file`, `at_file_supplied`, and mode flags like `shared_obj`, `static_obj`, `rflag`, `strip_flag`, and `lto_mode`.
- Symbol classification is represented by `enum symkind` and `is_ctor_dtor(const char *)`, which identifies `GLOBAL__I_*`, `GLOBAL__D_*`, DWARF EH tables, AIX-specific init/fini forms, and related names.
- Link-scan phases use `enum scanpass` (`PASS_FIRST`, `PASS_OBJ`, `PASS_LIB`, `PASS_SECOND`, `PASS_LTOINFO`) plus `scanfilter` bitmasks.
- Key workflows are implemented by `main`, `do_link`, `scan_prog_file`, `maybe_run_lto_and_relink`, `write_c_file*`, `write_aix_file`, `scan_libraries`, `tool_cleanup`, `process_args`, and `post_ld_pass`.
- Platform-specialized helpers include AIX export-list support and Darwin `dsymutil` post-link processing under `COLLECT_RUN_DSYMUTIL`.

## Control flow
- Program startup begins in `main(int argc, char **argv)`. It expands `@file` arguments, strips collect2-private flags with `process_args`, initializes diagnostics/signals/locale helpers, builds temp-file names, and discovers the real `ld`, `nm`, `strip`, compiler, and optional `ldd` executables via `COMPILER_PATH`, `PATH`, and target-specific suffix rules.
- The argument-processing phase also parses `COLLECT_GCC_OPTIONS` to inherit compiler options relevant to sub-invocations, infer `save_temps`, `dumppfx`, output naming, and LTO mode, and build the compile command for the generated ctor/dtor C file.
- `main` then partitions linker arguments into first-pass linker argv (`ld1_argv`), second-pass linker argv (`ld2_argv`), and the object-file list used for later LTO checks.
- On AIX/export-list builds, an early object/library scan runs before the first link so constructors/destructors and exports can be kept alive even when the linker would otherwise garbage-collect them. This can also emit the export file used in the final link.
- If the link can terminate early (`-r` or collection disabled), `do_link(ld1_argv, ...)` performs a single link and exits after optional LTO relink and post-link hooks.
- Otherwise `scan_prog_file` examines either the first-pass output or the input objects/libraries, collecting constructor, destructor, init/fini, and frame-table symbols. `scan_libraries` may extend this with `ldd`-discovered shared-library dependencies on supported targets.
- If nothing interesting is found, `collect2` may still perform the initial link, optional LTO relink, optional `strip`, and `post_ld_pass`, but it skips glue generation.
- If collected symbols exist, `sort_ids` orders ctors/dtors by priority, `write_c_file` emits a generated C translation unit containing dispatch tables and init/fini functions, `gcc` compiles that file into `o_file`, and a second link incorporates the generated object.
- When `lto_mode` is enabled, `maybe_run_lto_and_relink` scans command-line objects for LTO sections, invokes `lto-wrapper` when necessary, replaces original object-file arguments with partition outputs, and relinks.
- Cleanup always funnels through `tool_cleanup` and `collect_atexit`, while subprocess execution and signal handling are delegated to `collect-utils.cc`.

## Dependencies
- Internal GCC headers: `tm.h`, `filenames.h`, `file-find.h`, `simple-object.h`, `lto-section-names.h`, `diagnostic.h`, `demangle.h`, `obstack.h`, `intl.h`, and `version.h`.
- Shared collect execution layer: `collect2.h`, `collect2-aix.h`, and `collect-utils.h`.
- External environment/toolchain dependencies include `ld`, `nm`, `gcc`, `strip`, optional `ldd`, optional `dsymutil`, and `COLLECT_LTO_WRAPPER`.
- Build-time conditionals control major behavior: `OBJECT_FORMAT_COFF` vs `OBJECT_FORMAT_NONE`, `COLLECT_EXPORT_LIST`, `SCAN_LIBRARIES`, `ENABLE_LTO`, `CROSS_DIRECTORY_STRUCTURE`, `TARGET_AIX_VERSION`, and `COLLECT_RUN_DSYMUTIL`.
- The COFF path uses either native `ldfcn` APIs or the compatibility layer from `collect2-aix.cc`.

## Integration points
- This file sits between the GCC driver and the real linker, inheriting options and environment from the driver and then invoking linker-side tools on the user's behalf.
- Generated ctor/dtor glue code integrates with compiler-emitted symbols such as `GLOBAL__I_*`, `GLOBAL__D_*`, `__register_frame_info_table*`, and AIX shared-library init/fini naming conventions.
- LTO integration depends on section scanning through `is_lto_object_file`, `lto-wrapper` output parsing, and substitution of partition object files into the final linker command line.
- On AIX, `write_aix_file` and early scanning integrate with export lists and archive-member iteration so constructor symbols are not discarded.
- On Darwin-like builds with `COLLECT_RUN_DSYMUTIL`, post-link hooks integrate debug-symbol bundle generation after successful links.

## Risks
- The file is globally stateful and heavily conditionalized by target macros, so reasoning about behavior requires matching the active build configuration. Regressions can hide in rarely compiled branches.
- `maybe_run_lto_and_relink` relies on pointer equality between original argv entries and the tracked object list; any refactoring that copies strings breaks the substitution logic.
- Tool discovery is complex and environment-sensitive. Small changes in `COMPILER_PATH`, target prefixes, or `COLLECT_GCC_OPTIONS` parsing can redirect the wrapper to the wrong subordinate tool.
- The generated glue code must match compiler and runtime ABI expectations precisely. Errors in init/fini naming, priority ordering, or frame-table registration can produce startup crashes or silent constructor ordering bugs.
- Cleanup around temporary files and output unlinking is delicate. `may_unlink_output_file` exists specifically to avoid deleting a protected user output file after partial link failure.
- AIX support is especially subtle: archives are scanned member-by-member, exports may need to be generated before linking, and shared-object constructor retention depends on early scans and target-specific conventions.

## Test/build signals
- Build signals are mostly configuration-specific: successful compilation requires the right target headers/macros for the chosen object-format path, plus collect-utils and optional collect2-aix support.
- High-value integration signals include:
  - correct ctor/dtor detection and generated glue when linking C++-style static initializers;
  - no unnecessary second link when scans find nothing;
  - correct LTO relink only when objects actually contain LTO sections;
  - correct `strip`, `dsymutil`, and export-list side effects when enabled.
- Debug/verbose output paths are rich and intentionally expose discovered tool paths, generated files, and symbol scans, making them useful validation aids during integration testing.
- Because many branches depend on environment variables like `COLLECT_GCC_OPTIONS`, `COLLECT_GCC`, and `COLLECT_LTO_WRAPPER`, end-to-end driver tests are more meaningful than isolated unit tests.
