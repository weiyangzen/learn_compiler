# Chunk Research: chunk_0e3b2a69444a_0002

Source path: `sources/gcc/gcc/gcc.cc`
Line range: 8747-11594

## Scope

This chunk covers the late GCC driver orchestration path after command-line decoding and spec setup: environment export for collect/LTO/offload, handling of print-only options, input-file classification and compilation, optional linking, final cleanup, compiler lookup, switch/spec validation, multilib selection/reporting, built-in spec functions, spec quoting helpers, driver state finalization, and JIT access to configure-time option defaults.

The first three lines are the tail of `driver::putenv_COLLECT_GCC`, whose function header and setup are outside this chunk. This report treats that as a visible cross-chunk continuation.

## Main APIs and Entry Points

- `driver::maybe_putenv_COLLECT_LTO_WRAPPER()` finds `lto-wrapper` when not doing compile-only work, quotes whitespace in the path, stores it in `lto_wrapper_spec`, and exports `COLLECT_LTO_WRAPPER`.
- `driver::maybe_putenv_OFFLOAD_TARGETS()` exports `OFFLOAD_TARGET_NAMES`, optionally `OFFLOAD_TARGET_DEFAULT`, then frees and clears `offload_targets`.
- `driver::handle_unrecognized_options()` reports every decoded switch that was never validated by specs, using `m_option_proposer` for did-you-mean suggestions.
- `driver::maybe_print_and_exit()` implements the driver's print/query modes: search directories, AutoFDO gcov version, file/program lookup, multilib/multiarch/sysroot queries, help/version output, and verbose configuration printing.
- `driver::prepare_infiles()` classifies inputs as compilable or explicit linker inputs, allocates `outfiles` and `explicit_link_files`, records per-file compiler state, and enforces the `-c/-S/-E -o` multiple-input restriction unless inputs are combinable.
- `driver::do_spec_on_infiles()` runs each input compiler's spec with `do_spec`, handles missing compiler specs, `-fcompare-debug` recompilation and final-insn comparison, cleanup queues, and `lang_specific_pre_link()`.
- `driver::maybe_run_linker(const char *argv0)` decides whether linking is needed, adjusts dump naming for link-time temporary files, resolves collect2/ld and LTO plugin details, rebuilds `COMPILER_PATH`/`LIBRARY_PATH`, runs `link_command_spec`, and diagnoses unused linker inputs when linking is skipped.
- `driver::final_actions()`, `driver::detect_jobserver()`, and `driver::get_exit_code()` perform final temp-file deletion/truncation, Make jobserver sanitization, and final status computation.
- `lookup_compiler()` maps explicit `-x` languages or filename suffixes to `struct compiler` specs, including alias specs and DOS/OS2 case-insensitive fallback.
- `validate_all_switches()`, `validate_switches_from_spec()`, and `validate_switches()` scan specs for `%{...}`, `%<...`, `%W{...}`, and `%@{...}` switch references and mark matching command-line switches as validated.
- `used_arg_t`, `default_arg()`, `find_multilib_os_dir_by_multilib_dir()`, `set_multilib_dir()`, and `print_multilib_info()` implement multilib option matching, defaults, exclusions, reuse, target hook override, and `-print-multi-lib` output.
- Built-in spec functions in this chunk include environment/file predicates, sanitizer predicates, outfile replacement/removal, version comparison, nested spec include, file/plugin lookup, assembler help banner, compare-debug dump/self options, pass-through library construction, dump option synthesis, numeric/debug/DWARF predicates, Fortran preinclude lookup, and argument joining.
- `convert_white_space()`, `quote_spec()`, and `quote_spec_arg()` provide low-level escaping for strings that will be re-parsed by the spec interpreter.
- `driver::finalize()` resets nearly all file-static driver state for in-process reuse, and `driver_get_configure_time_options()` expands `OPTION_DEFAULT_SPECS` enough for JIT clients to observe configure-time default options.

## Control Flow

### Print and early-exit path

`maybe_print_and_exit()` is a priority-ordered dispatcher. Most `-print-*` requests print one answer and return `0` to stop the driver. Help and version are special: without `-v` they exit, but with `-v` they print the driver's own data, flush stdout, and allow later subprocess specs to print their own help/version output using synthetic input state set up earlier.

Program lookup has linker-specific behavior: if `-print-prog-name=ld` is combined with `use_ld`, the code first tries a configured `DEFAULT_LINKER` name with the selected suffix, then falls back to `find_a_program()`. Sysroot and multilib print paths depend on globals populated earlier by command processing and multilib setup.

### Compile and link orchestration

`prepare_infiles()` first rejects the no-real-input case, then initializes output/linker bookkeeping. Each input is looked up through `lookup_compiler()`. Recognized compilers set `infiles[i].incompiler`, while unrecognized or `*` language inputs become explicit linker files. `combine_inputs` starts true for `-o` or WPA mode and is cleared if any input compiler is not combinable.

`do_spec_on_infiles()` re-establishes `%i` state with `set_input()`, defaults `%o` to the input name, runs the selected compiler spec, and marks the file compiled. The compare-debug branch swaps `switches`, `n_switches`, and allocation counts to the second-pass switch vector, reruns the same spec, restores the original vector, and compares the two final-insns dump files. Per-file failure deletes queued failure outputs and increments `errorcount`; success clears the failure queue.

After all inputs, the function resets `set_input()` to the first compilable or explicitly-language-selected file so link specs using `%b` have a stable basename, then invokes `lang_specific_pre_link()` if no errors are pending.

`maybe_run_linker()` counts linker inputs from explicit linker files and non-null compiler outputs. Before invoking link specs it rewrites `dumpdir`/`outbase` state so link-time dumps are based on the final output name rather than the last input. It then detects jobserver state, resolves `collect2` fallback to `ld`, locates the LTO linker plugin when requested or default-enabled, exports collect search paths, optionally prints linker help, and executes `link_command_spec`. If no linker actually ran, explicit linker inputs that were not forced by `-x *` produce warnings and missing-file errors.

### Spec validation and multilib selection

Spec validation is a recursive parser over the subset of spec syntax that references command-line options. It ignores suffix matches that start with `.` or `,`, supports negation, exact and starred prefix matches, disjunction/conjunction separators, and nested specs after `:`. Only known switches, or switches referenced from user specs, become validated.

Multilib setup first tokenizes `multilib_defaults` into `mdswitches`. `used_arg_t::operator()` lazily canonicalizes live command-line switches through `multilib_matches`, then augments that set with compatible defaults from `MULTILIB_DEFAULTS`/`multilib_options`. `set_multilib_dir()` rejects excluded option combinations, scans `multilib_select` plus `multilib_reuse`, records the first matching multilib directory, separately records an OS directory/multiarch directory from entries whose non-default options match, and finally lets `targetm_common.compute_multilib()` override or compute the result. If the target hook produces only `multilib_dir`, `find_multilib_os_dir_by_multilib_dir()` tries to recover the paired OS and multiarch directories from `multilib_select`.

`print_multilib_info()` walks `multilib_select` for user-visible output, suppressing duplicate paths, excluded entries, default-only variants, negative options, and OS-directory-only records. It appends `multilib_extra` options with `@` separators.

### Built-in spec functions

The spec functions mostly return either `NULL` for no expansion or an allocated/string-literal expansion consumed by the spec interpreter. File predicates require absolute paths and `R_OK` access. Version comparison validates dotted numeric versions with POSIX regex and compares with `strverscmp()`. Outfile mutation functions directly rewrite `outfiles[]`. Compare-debug helpers cooperate with `do_spec_on_infiles()` by generating or preserving final-insns dump filenames, seeding `-frandom-seed`, and constructing the second-pass option removal/addition spec. Dump helpers synthesize `-dumpdir`, `-dumpbase`, and `-dumpbase-ext` according to explicit dump settings, input basename state, output base state, and compare-debug mode.

### Finalization and reuse

`driver::finalize()` is a broad reset for embedders that re-run the driver in-process. It restores environment changes, finishes diagnostics, frees obstacks, dynamic specs, compiler entries, path prefix lists, switches, input/output arrays, multilib default switches, temp queues, and compare-debug state, then resets many scalar globals to compile-time defaults. `driver_get_configure_time_options()` is a smaller standalone path: initialize enough obstack/option state, expand option default specs into `switches`, call the supplied callback with each option string, then free the temporary obstacks and reset `n_switches`.

## State Mutated

- Environment variables: `COLLECT_LTO_WRAPPER`, `OFFLOAD_TARGET_NAMES`, `OFFLOAD_TARGET_DEFAULT`, `COMPILER_PATH`, `LIBRARY_PATH_ENV`, sanitized `MAKEFLAGS`, and environment changes later restored by `env.restore()`.
- Spec globals: `lto_wrapper_spec`, `linker_name_spec`, `linker_plugin_file_spec`, `lto_gcc_spec`, `link_command_spec`, static spec list entries, `processing_spec_function`, and `spec_undefvar_allowed` consumers.
- Input/output state: `infiles[*].incompiler`, `compiled`, `preprocessed`, `outfiles`, `explicit_link_files`, `input_file_number`, `input_file_compiler`, `gcc_input_filename`, `input_basename`, `input_suffix`, `basename_length`, `suffixed_basename_length`, `outbase`, and `outbase_length`.
- Error and execution state: `errorcount`, `greatest_status`, `signal_count`, `execution_count`, `failure_delete_queue`, `always_delete_queue`, and temp-file globals.
- Switch state: `switches[*].validated`, `switches`, `n_switches`, `n_switches_alloc`, compare-debug alternate switch arrays, and `used_arg`'s cached multilib switch set.
- Multilib state: `mdswitches`, `n_mdswitches`, `multilib_dir`, `multilib_os_dir`, `multiarch_dir`, and allocations in `multilib_obstack`.
- Dump/temp naming state: `dumpdir`, `dumpbase`, `dumpbase_ext`, `dumpdir_length`, `dumpdir_trailing_dash_added`, and `totruncate_file`.
- Cleanup/reset state in `finalize()`: option vectors, path prefixes, compiler table, user spec list, `specs`, static specs, `extra_specs`, language/input counters, collect and option obstacks, and driver mode flags such as `have_c`, `have_o`, `print_help_list`, `print_version`, and `print_subprocess_help`.

## Dependencies

- Earlier driver setup: command decoding populates `switches`, `infiles`, print flags, `have_c`, `have_o`, `have_E`, `use_ld`, `offload_targets`, sanitizer/debug globals, dump globals, and language-specific counters.
- Spec machinery defined earlier in `gcc.cc`: `do_spec`, `do_spec_1`, `do_spec_2`, `do_option_spec`, `set_input`, `check_live_switch`, `switch_matches`, `set_static_spec_owned`, `set_static_spec_shared`, `find_file`, `find_a_file`, `find_a_program`, `putenv_from_prefixes`, `build_search_list`, `read_specs`, `clear_args`, and temp-file queue functions.
- GCC diagnostics and option infrastructure: `error`, `warning`, `fatal_error`, `inform`, `seen_error`, `diagnostic_finish`, `m_option_proposer`, `global_dc`, `input_location`, option flags such as `flag_sanitize`, `debug_info_level`, and `dwarf_version`.
- Host/system APIs and portability macros: `access`, `open`, `read`, `close`, `truncate`, `gettimeofday`, `time`, `getpid`, `regcomp`, `regexec`, `strverscmp`, `IS_ABSOLUTE_PATH`, `HOST_BIT_BUCKET`, `HAVE_DOS_BASED_FILE_SYSTEM`, `HAVE_LTO_PLUGIN`, `DEFAULT_LINKER`, and executable suffix macros.
- Target and build-time configuration: `targetm_common.compute_multilib`, `multilib_select`, `multilib_matches`, `multilib_defaults`, `multilib_exclusions`, `multilib_reuse`, `multilib_options`, `multilib_extra`, `OPTION_DEFAULT_SPECS`, `LTOPLUGINSONAME`, sysroot macros, and target include-directory macros.
- Language hooks and external support: `lang_specific_extra_outfiles`, `lang_specific_pre_link()`, `compare_files()`, `jobserver_info`, `init_opts_obstack()` from `opts.cc`, and `driver_get_configure_time_options()` clients in JIT-facing code.

## Risks and Invariants

- Several parsers assume generated spec strings are well formed and advance by hand until spaces, semicolons, or NUL. Malformed `multilib_*` data triggers `fatal_error`, but some local scans such as `while (*++p != ';')` rely on prior format guarantees.
- `used_arg_t::operator()` lazily initializes and recursively calls `used_arg()` while building default compatibility. Its `mswitches` allocation must happen before recursion, and `finalize()` must clear the cache before in-process reuse.
- `maybe_run_linker()` mutates dump naming state before linking and frees `outbase`. Later code must not expect per-input basename state after this point.
- Compare-debug temporarily swaps global switch-vector pointers and counts. Any code called during the second `do_spec()` must tolerate the alternate switch set and must not retain stale pointers across the swap.
- Spec helper return values mix borrowed argv strings, string literals, obstack memory, and heap allocations. The spec interpreter's ownership conventions are external and must be followed to avoid leaks or invalid frees.
- `pass_through_libs_spec_func()` checks archive names with `argv[n] + strlen(argv[n]) - 2`; it assumes arguments are at least two bytes long when not options.
- `driver::finalize()` is intentionally broad but depends on initialization symmetry. Calling it after partial initialization, or calling driver paths after finalization without reinitializing obstacks/spec tables, can expose null or freed globals.
- The print/help path deliberately sometimes continues after printing. Callers must honor the return value from `maybe_print_and_exit()` rather than treating every print flag as terminal.
- `lookup_compiler()` scans `compilers` backwards so later-added specs override earlier defaults. Alias recursion passes `NULL, 0` for name/length; callers must not expect suffix matching in that recursive path.
- Multilib OS and multiarch extraction treats colon-separated subdirectory metadata specially. `multilib_dir` can alias `multilib_os_dir` when no explicit OS dir exists, so cleanup/reset must account for ownership through obstack/final process lifetime rather than blindly freeing both in normal flow.

## Unresolved Cross-Chunk References

- `driver::putenv_COLLECT_GCC()` begins before line 8747; only its final `obstack_grow(argv0)` and `xputenv()` are visible here.
- `driver::main()` and the exact ordering of calls to the methods in this chunk are defined earlier. This chunk reveals dependencies between methods but not the top-level sequencing and early-return logic.
- Command-line decoding, option validation source data, and initial population of `switches`, `infiles`, `explicit_link_files`, `print_*` flags, `offload_targets`, dump settings, and sanitizer/debug globals are outside this range.
- Core spec interpreter functions (`do_spec`, `do_spec_1`, `do_spec_2`, `handle_braces`, spec function dispatch, `%` escape semantics) are defined earlier; this chunk only provides validation helpers and many callee spec functions.
- File/path lookup and prefix construction (`add_prefix`, `add_sysrooted_hdrs_prefix`, `find_a_file`, `find_a_program`, `build_search_list`) are declared or used here but implemented outside this chunk.
- `lang_specific_pre_link()`, `compare_files()`, `jobserver_info`, `targetm_common.compute_multilib()`, `init_opts_obstack()`, and JIT callers of `driver_get_configure_time_options()` are external to this chunk.
- The static tables that register these built-in spec functions and static specs are defined earlier, so this chunk does not by itself show every `%:function` name mapped to each implementation.
