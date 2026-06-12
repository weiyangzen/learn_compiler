# Research: sources/gcc/gcc/lto-wrapper.cc

## Purpose
`lto-wrapper.cc` is the external driver used by `collect2` and the linker plugin to turn a set of object files with embedded LTO IL into either one final LTO object or a WHOPR/WPA plus LTRANS job graph. It is responsible for recovering saved per-object compiler options, reconciling them with link-line options, invoking `lto1`, scheduling LTRANS work, preparing offload images, and printing the produced object paths to stdout for the caller.

## Important APIs/data structures
- `enum lto_mode_d` tracks whether the wrapper will do plain LTO, WHOPR, or nothing.
- Global temporaries such as `ltrans_output_file`, `flto_out`, `input_names`, `output_names`, `offload_names`, and `makefile` record files that must survive long enough to be handed to the linker and then cleaned up.
- `get_options_from_collect_gcc_options`, `merge_flto_options`, `merge_and_complain`, `append_compiler_options`, `append_linker_options`, and `append_offload_options` form the option-reconstruction pipeline. They use GCC’s `vec<cl_decoded_option>` and `cl_options` metadata rather than re-parsing strings ad hoc.
- `find_and_merge_options` uses `simple_object_start_read` / `simple_object_find_section` to read `.opts` payloads from LTO sections and merge those saved options into the wrapper’s decoded-option state.
- `compile_offload_image` and `compile_images_for_offload_targets` discover per-target `mkoffload` tools from `COMPILER_PATH`, pass merged options plus target-specific `-foffload-options`, and emit synthesized device objects.
- `debug_objcopy` copies `.gnu.debuglto_*` sections into temporary objects so early debug info can survive the link pipeline.
- `run_gcc` is the orchestration entrypoint. `main` only sets diagnostics/signal/cleanup state and delegates to it.

## Control flow
`main` initializes diagnostics, registers `lto_wrapper_cleanup` with `atexit`, expands `@file` arguments, and enters `run_gcc`. `run_gcc` first requires `COLLECT_GCC` and `COLLECT_GCC_OPTIONS`, optionally folds in `COLLECT_AS_OPTIONS`, and decodes the result into a base option vector. It then scans every incoming argument: regular flags are preserved, object-like inputs are opened, and LTO or offload option sections are discovered with `find_and_merge_options`.

After the scan, the wrapper builds a new `lto1` argv beginning with `collect_gcc -xlto -c`, then appends merged compiler and linker options. It derives mode and parallelism from `-flto`, `-flto=jobserver`, `-flto=auto`, `-flto_partition`, `-flinker-output`, and incremental-cache options. `no_partition` or `-flinker-output=rel` forces plain LTO; otherwise it configures WHOPR/WPA and may choose `make`-driven parallel LTRANS.

If offload objects are present, the wrapper reads the generated object list file, merges `OFFLOAD_SECTION_NAME_PREFIX` options from those files, invokes per-target `mkoffload` compilers, and may emit a copied `crtoffloadtable*.o`. If there is offload work but no LTO IL, it exits after printing those outputs.

For plain LTO, `run_gcc` builds one `lto1` invocation producing `flto_out`, executes it with `fork_execute`, optionally copies debug-only objects, and prints the resulting object paths. For WHOPR, it runs WPA first with `-fltrans-output-list=...`, reads the generated job list and priorities, optionally consults the `lto_ltrans_cache`, then either executes each `-fltrans` job serially or writes a temporary makefile and lets `make` handle prioritized parallel LTRANS builds. Final output object names and any early-debug objects are printed to stdout. Cleanup uses `tool_cleanup` / `maybe_unlink` to delete temporaries unless `save_temps` is active.

## Dependencies
- GCC driver/option infrastructure: `opts.h`, `options.h`, `opts-diagnostic.h`, `opt-suggestions.h`, `opts-jobserver.h`, `cl_decoded_option`, and `decode_cmdline_options_to_array`.
- Object-section helpers: `simple-object.h` and `lto-section-names.h`.
- Process execution helpers from `collect-utils.h`: `fork_execute`, `collect_execute`, `do_wait`, `pex_one`, `unlink_if_ordinary`, `setup_signals`, and `utils_cleanup`.
- LTRANS cache support from `lto-ltrans-cache.h`.
- POSIX/threading facilities for file I/O, `make` probing, affinity probing, and temp-file handling.

## Integration points
- Upstream callers are `collect2` and the linker plugin, which expect newline-delimited output object names on stdout.
- The wrapper relies on `lto1` understanding the reconstructed option set, including `-fwpa`, `-fltrans`, `-dumpbase`, `-fltrans-output-list`, and incremental-link settings.
- Offload integration depends on environment variables set by the GCC driver: `OFFLOAD_TARGET_NAMES`, `OFFLOAD_TARGET_DEFAULT`, `COMPILER_PATH`, and `LIBRARY_PATH`.
- The generated early debug objects are not consumed internally; they are emitted for the outer linker flow to preserve DWARF/LTO debug sections.
- Jobserver support integrates with GNU make semantics through `jobserver_info` and environment-preserved `MAKEFLAGS`.

## Risks
- Option merging is intentionally selective and imperfect; comments note that many options are neither true unions nor intersections. Mismatched assembler options trigger a warning and wholesale dropping of `-Xassembler` / `-Wa` data.
- The wrapper assumes the `.opts` sections, WPA output list, and offload object manifest are well-formed. Corruption generally escalates to `fatal_error`.
- Parallel behavior depends on functioning `make` and possibly jobserver state. If jobserver is requested but inactive, behavior falls back and can silently reduce expected parallelism.
- Temp-file lifecycle is complex. Incorrect ownership assumptions between the wrapper, `collect2`, and cache code could leak or prematurely delete files.
- `copy_file` and several parsing helpers are straightforward but minimally defensive; partial I/O and malformed newline handling are treated as fatal late in the flow.

## Test/build signals
- The file contains explicit UX signals for misconfiguration: missing `COLLECT_GCC*` environment, absent `mkoffload`, invalid offload manifest format, unsupported jobserver state, and corrupted WPA output files all produce diagnostics.
- `print_lto_docs_link` is used when serial fallback or jobserver trouble suggests user-visible configuration problems around `-flto`.
- `make_exists`, affinity probing in `init_num_threads`, and cache-lock warnings are built-in runtime probes that reveal expected execution environments.
- Successful operation is observable by stdout: the wrapper always prints the exact output object paths that the caller should link next.
