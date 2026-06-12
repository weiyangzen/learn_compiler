# Research: sources/gcc/gcc/gcc.cc

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_180c23d55c51_0001: lines 1-8746
- chunk_0e3b2a69444a_0002: lines 8747-11594

## Synthesized Findings

### chunk_180c23d55c51_0001 lines 1-8746

# Chunk Research: chunk_180c23d55c51_0001

Source path: `sources/gcc/gcc/gcc.cc`  
Line range: 1-8746

## Scope And Role

This chunk is the first 8,746 lines of GCC's main compiler driver implementation. It establishes the driver's environment handling, built-in spec language, default specs, compiler suffix table, search-prefix machinery, temporary-file lifecycle, command execution, option decoding, input-file classification, spec expansion engine, ICE reproduction support, and the start of the `driver` class orchestration.

The visible code is a large but incomplete part of `gcc.cc`: it includes the main setup and spec-processing substrate, then ends mid-body in `driver::putenv_COLLECT_GCC`. Later `driver` methods such as LTO/offload environment setup, unrecognized-option diagnostics, infile preparation, per-input spec execution, linker invocation, cleanup, and final exit-code selection are declared here but implemented after this chunk.

Important visible phases:

- Lines 1-220 introduce the file purpose, includes, `env_manager`, executable/object suffix defaults, sysroot/global option state, and forward declarations.
- Lines 221-1835 define major driver globals, the spec language comments, built-in specs, compiler suffix rules, prefix-list structures, spec-list structures, and static spec functions.
- Lines 1843-2209 initialize specs, mutate static/dynamic specs, and define command argument vectors plus temp-name metadata.
- Lines 2217-3319 implement arg storage, response-file generation, spec-file loading/parsing, temporary file queues, prefix iteration, search-list construction, file/program lookup, and prefix insertion.
- Lines 3333-3611 implement subprocess execution with pipes, wrappers, optional valgrind wrapping, verbose/`-###` printing, status collection, process timing, and ICE repro trigger on cc1 failures.
- Lines 3620-4804 define switch/input storage, filename conversion, help text, option-vector helpers, offload option parsing, the main `driver_handle_option`, option handler setup, and the start of `process_command`.
- Lines 4805-5720 complete `process_command`, including relocated prefix setup, language-specific driver rewriting, environment search paths, option decoding, hardened-linker defaults, dump/save-temp naming policy, compare-debug handling, toolchain search-prefix setup, and spec undefined-variable policy.
- Lines 5727-7597 implement `set_collect_gcc_options`, current-input state, spec command expansion, `%` escape handling, response-file substitution, spec functions, and braced spec conditionals.
- Lines 7599-8287 implement live-switch filtering, switch emission, configuration printing, ICE reproduction retry/report generation, `find_file`, `is_directory`, `set_input`, fatal-signal cleanup, and compare-debug file comparison.
- Lines 8289-8746 start the `driver` class body: constructor/destructor, `driver::main`, argv expansion/decoding, global initialization, multilib string construction, spec setup, and the first two lines of `driver::putenv_COLLECT_GCC`.

## APIs And Data Declarations

Environment and global driver state:

- `env_manager` wraps `::getenv`, `::putenv`, `setenv`, and `unsetenv`, with optional debug logging and restoration support. The singleton `env` centralizes environment access after `getenv`/`putenv` are poisoned.
- Driver flags include `is_cpp_driver`, `at_file_supplied`, `print_help_list`, `print_version`, `completion`, `verbose_only_flag`, `print_subprocess_help`, `use_ld`, and `report_times_to_file`.
- Sysroot and dump/temp state includes `target_system_root`, `target_system_root_changed`, `target_sysroot_suffix`, `target_sysroot_hdrs_suffix`, `save_temps_flag`, `save_temps_overrides_dumpdir`, `dumpdir`, `dumpbase`, `dumpbase_ext`, `dumpdir_length`, `dumpdir_trailing_dash_added`, `outbase`, and `outbase_length`.
- Link behavior state includes `avoid_linker_hardening_p`, `static_p`, `offload_targets`, optional `offload_targets_default`, `cross_compile`, and `greatest_status`.
- Allocation uses two obstacks: `obstack` for general driver/spec string construction and `collect_obstack` for environment variables passed to `collect2` and related tools.

Spec and compiler mapping APIs:

- The file defines the GCC specs language in comments and then implements it through `do_spec`, `do_spec_2`, `do_spec_1`, `handle_braces`, `process_brace_body`, `lookup_spec_function`, `eval_spec_function`, and `handle_spec_function`.
- Built-in spec strings include `asm_debug`, `cpp_spec`, `cc1_spec`, `cc1plus_spec`, `link_spec`, `lib_spec`, `libgcc_spec`, `startfile_spec`, `endfile_spec`, `linker_name_spec`, `link_command_spec`, `sysroot_spec`, `self_spec`, and many target-conditional macro-derived spec fragments.
- `struct default_spec`, `struct user_specs`, `struct compiler`, `struct spec_list`, and optional `struct spec_list_1` model configure defaults, user `-specs=` files, suffix-to-compiler rules, named specs, and target `EXTRA_SPECS`.
- `default_compilers` maps common suffixes and pseudo-suffixes to specs. Visible entries cover unsupported-language stubs, C, C headers/PCH, preprocessed C, assembler, and assembler-with-cpp; `specs.h` and `EXTRA_DEFAULT_COMPILERS` add target/language-specific entries at build time.
- `static_spec_functions` registers `%:function(args)` handlers including `getenv`, `if-exists`, `sanitize`, `replace-outfile`, `version-compare`, `include`, `find-file`, `find-plugindir`, compare-debug helpers, dump helpers, offload-related library pass-through, numeric comparisons, Fortran preinclude discovery, and `join`. Many function bodies are outside this chunk.
- `init_spec`, `set_static_spec`, `set_static_spec_owned`, `set_static_spec_shared`, and `set_spec` initialize and mutate named specs, taking ownership rules into account.
- `load_specs` and `read_specs` load external specs, normalize line endings, parse named spec sections, `%include`, `%include_noerr`, and `%rename`, and extend either the named spec list or the compiler suffix table.

Command, tempfile, and prefix APIs:

- `argbuf` stores the current command's argv; `at_file_argbuf` stores arguments being written to a temporary response file; `alloc_args`, `clear_args`, `store_arg`, `open_at_file`, `make_at_file`, and `close_at_file` manage these vectors.
- `record_temp_file`, `delete_if_ordinary`, `delete_temp_files`, `delete_failure_queue`, and `clear_failure_queue` manage files deleted on success or failure.
- `struct prefix_list` and `struct path_prefix` represent ordered search prefixes for executables, startfiles/libraries, and includes. Global prefix lists are `exec_prefixes`, `startfile_prefixes`, and `include_prefixes`.
- `for_each_path` is a templated iterator over a prefix list. It optionally tries multilib, OS multilib, machine/version, machine-only, multiarch, and plain path variants, with callback-provided early exit.
- `build_search_list` and `putenv_from_prefixes` build `COMPILER_PATH`/`LIBRARY_PATH`-style environment variables from prefix lists.
- `access_check`, `find_a_file`, `find_a_program`, `add_prefix`, `add_sysrooted_prefix`, and `add_sysrooted_hdrs_prefix` implement executable/library/header lookup and prefix insertion.
- `execute` splits `argbuf` at pipe separators, resolves program paths, inserts `-wrapper` command prefixes, prints commands for `-v`/`-###`, optionally wraps commands in valgrind, runs subprocesses through libiberty `pex`, records timings, handles statuses/signals, updates `greatest_status`, and triggers ICE repro generation for cc1-like crashes.

Option and input APIs:

- `struct infile` stores an input name, language, matching compiler, compiled/preprocessed flags, and whether it is artificial. `infiles`, `n_infiles`, and `outfiles` are the visible per-input/output arrays.
- `struct switchstr *switches`, `n_switches`, and `n_switches_alloc` store saved command-line switches. Compare-debug keeps alternate switch arrays in `switches_debug_check`, `n_switches_debug_check`, and `n_switches_alloc_debug_check`.
- `convert_filename` optionally rewrites target executable/object suffixes.
- `display_help` prints driver-level help text; subprocess help/version forwarding is handled by option state and specs.
- `add_preprocessor_option`, `add_assembler_option`, and `add_linker_option` accumulate `-Wp,`, `-Wa,`, and `%x`/linker options.
- `alloc_infile`, `add_infile`, `alloc_switch`, and `save_switch` append input files and switch records.
- `driver_unknown_option_callback`, `driver_wrong_lang_callback`, `driver_handle_option`, and `set_option_handlers` integrate the driver with GCC's option decoder and the common/target option handlers.
- Offload helpers `check_offload_target_name`, `check_foffload_target_names`, `handle_foffload_option`, and `forward_offload_option` validate `-foffload*` arguments and synthesize selected `-foffload-options=` switches.
- `process_command` is the main early command processor. It discovers relocated prefixes, invokes `lang_specific_driver`, builds environment-derived search prefixes, decodes all options, registers input files, applies default offload targets, handles `-fhardened` link defaults, computes dump/save-temp naming state, handles `GCC_COMPARE_DEBUG`, adds standard tool/startfile prefixes, and finalizes the switch and input arrays.

Spec expansion APIs:

- `set_collect_gcc_options` builds the quoted `COLLECT_GCC_OPTIONS` environment variable from live saved switches plus `-dumpdir`.
- `set_input` initializes `gcc_input_filename`, `input_basename`, `basename_length`, `suffixed_basename_length`, `input_suffix`, and stat state for the current input.
- `end_going_arg` finalizes a currently growing spec argument, resolves `%s` libraries and `%T` linker scripts, records output files, and stores temp deletion metadata.
- `insert_wrapper` parses comma-separated `-wrapper` strings and prepends them to `argbuf`.
- `do_option_spec` applies configure-time option default specs by substituting `%(VALUE)`.
- `do_self_spec` expands self specs into synthetic driver options, decodes them, and appends resulting switches while permanently marking elided original switches.
- `struct spec_path::operator()` is the callback for `%D`, `%P`, and `%I` path expansion. It emits options such as `-L`, runpath options, and `-isystem`.
- `compile_input_file_p`, `do_specs_vec`, and `putenv_COLLECT_AS_OPTIONS` are small helpers for combined inputs, accumulated option vectors, and assembler-option environment propagation.
- `do_spec_1` implements the visible `%` escape language. Visible cases include input/output basenames (`%b`, `%B`, `%i`, `%o`), temp names (`%g`, `%u`, `%U`, `%j`, `%|`, `%m`), deletion/output markers (`%d`, `%w`, `%W`, `%V`), include/library/linker path expansions (`%I`, `%D`, `%P`, `%s`, `%T`, `%R`), named spec expansion (`%(...)`), spec functions (`%:...`), switch conditionals (`%{...}`), switch removal/retention (`%<`, `%>`), option vectors (`%x`, `%X`, `%Y`, `%Z`), built-in spec dispatch (`%1`, `%2`, `%a`, `%A`, `%C`, `%E`, `%l`, `%L`, `%G`, `%S`), target suffix `%O`, and diagnostics `%e`/`%n`.
- `handle_braces` supports ordered switch substitution, disjunctions, negation, suffix matches, spec-name matches, nested spec functions, and n-way choice bodies. `process_brace_body` runs matched bodies and repeats `%*` bodies for every matching switch.
- `check_live_switch` implements simple switch liveness/override rules for `-O`, `-W`, `-f`, `-m`, and `-g` options, while `give_switch` emits saved switches into the current spec expansion and marks them validated.

Diagnostics, repro, and driver orchestration APIs:

- `print_configuration` emits target, configure arguments, thread model, compression support, and driver/compiler version information.
- `files_equal_p`, `check_repro`, `run_attempt`, `insert_comments`, `do_report_bug`, and `try_generate_repro` implement automatic retry and preprocessed-source generation for reproducible internal compiler errors.
- `fatal_signal` deletes temp files and re-raises fatal signals.
- `compare_files` compares the two outputs used by `-fcompare-debug`, using mmap when available and byte-by-byte fallback otherwise.
- `driver::driver` initializes `env` and class pointers. `driver::~driver` frees `explicit_link_files` and `decoded_options`.
- `driver::main` wires the high-level sequence: set program name, expand response files, decode argv, initialize globals, build multilib specs, set up specs, set collect environment, handle completion/early printing, prepare inputs, run per-input specs, maybe link, finalize, and return exit code.
- `driver::set_progname`, `expand_at_files`, `decode_argv`, `global_initializations`, `build_multilib_strings`, and `set_up_specs` are fully visible. `driver::putenv_COLLECT_GCC` starts at the chunk end and is incomplete.

## Control Flow

The high-level driver path visible in `driver::main` is linear but state-heavy:

1. `set_progname` derives `progname` from `argv[0]`.
2. `expand_at_files` expands user response files and records whether any were supplied so later `%@{...}` and `%o`/`%i` response-file emission can mirror that style.
3. `decode_argv` initializes option state and decodes raw argv into `cl_decoded_option` records.
4. `global_initializations` initializes diagnostics, localization, signal cleanup, stack limits, `argbuf`, and `obstack`.
5. `build_multilib_strings` concatenates generated raw multilib arrays into spec-visible strings.
6. `set_up_specs` calls `process_command`, copies the built-in compiler table, loads built-in and external specs, applies configure defaults and self specs, processes sysroot/startfile/user specs, sets compare-debug alternate switch arrays, validates switches against specs, and computes the selected multilib directory.
7. The rest of `driver::main` calls methods whose bodies are outside this chunk, beginning with environment propagation and ending with infile compilation/linking/finalization.

`process_command` is the main option-state builder:

1. It reads `GCC_EXEC_PREFIX`, truncates `version_string` into `compiler_version`, and prescans for `-no-canonical-prefixes`.
2. It derives relocated `gcc_exec_prefix` and `gcc_libexec_prefix` from `argv[0]` unless an environment override exists.
3. It calls `lang_specific_driver`, so language front ends can add/remove/rewrite decoded options before the generic driver processes them.
4. It imports `COMPILER_PATH`, `LIBRARY_PATH`, and `LPATH` into prefix lists, respecting cross-compile restrictions.
5. It prescans for `-c`, `-S`, or `-E`, then decodes every option with `read_cmdline_option`; input-file pseudo-options are stored directly in `infiles`.
6. It applies default offload targets, `-fhardened` link defaults, `-gtoggle`, output-vs-input conflict checks, and dump/save-temp naming rules.
7. It disables `-pipe` when save temps are requested and synthesizes `-fcompare-debug=` from `GCC_COMPARE_DEBUG` when needed.
8. It adds standard exec/startfile prefixes and target-tool prefixes, optionally relocates sysroot, warns on ineffective trailing `-x`, creates a dummy input for subprocess help/version queries, decides whether undefined spec variables are tolerated, and terminates both switch and input arrays with sentinel entries.

Spec-file setup is incremental:

1. `init_spec` builds the named spec chain from `EXTRA_SPECS` and `static_specs`, and may rewrite `libgcc_spec`, `asm_spec`, and `link_spec` based on target features.
2. `read_specs` loads external specs and either updates named specs (`*name:`), replaces `link_command_spec`, or appends compiler suffix entries.
3. `set_up_specs` loads the default specs file, a machine-suffix specs file, user `-specs=` files, and any `self_spec` entries in that order.
4. Self specs are not commands: `do_self_spec` expands them to synthetic driver options and decodes those options back into `switches`.

Command execution flow:

1. A spec expansion appends arguments to `argbuf`; line breaks in a spec finish a command.
2. `do_spec` calls `do_spec_2`, flushes any trailing `|`, updates `COLLECT_GCC_OPTIONS`, and calls `execute` if `argbuf` is nonempty.
3. `execute` optionally resolves and wraps the first program, splits commands at `|`, resolves each program through `find_a_program`, and prints the command in normal verbose or shell-quoted `-###` form.
4. If execution is enabled, it starts a `pex_obj`, launches each pipeline stage, waits for statuses, optionally reports times, updates `execution_count`, `signal_count`, and `greatest_status`, and returns `-1` on fatal subprocess exit.
5. Signals such as SIGINT/SIGTERM/SIGQUIT/SIGKILL are reported as fatal user/environment termination; SIGPIPE is suppressed if another failure already occurred; other signals become internal errors.

Spec expansion flow:

1. `do_spec_2` resets transient spec state, then calls `do_spec_1`.
2. Ordinary characters grow the current obstack argument. Whitespace ends the current argument. Newlines execute the current command and clear argument buffers.
3. `%` escapes either append text, set flags for the next argument, recursively process named specs, evaluate conditionals/functions, or emit saved switches and path lists.
4. Temporary-name escapes first honor `-pipe`, then `-save-temps`, then cached `%g`/`%U` temp associations, and finally `make_temp_file`. Deletion queues are updated when the finalized argument is stored.
5. `%{...}` conditionals parse a sequence of atoms, mark or test matching switches/suffixes/spec types, and execute the chosen body through recursive `do_spec_1`.
6. Spec functions are evaluated in an isolated argument context; the function return string, if non-null, is then processed as a spec in the caller's context.

ICE repro flow:

1. `execute` invokes `try_generate_repro` when the first command is a cc1-like compiler, it exits with `ICE_EXIT_CODE`, and bug-report generation is enabled.
2. `try_generate_repro` rejects unsuitable cases such as stdin, preprocessing-only commands, ambiguous `-o`, missing `-quiet`, or `-ftime-report`.
3. It rewrites output to stdout, adds deterministic options, optionally disables ASLR, and retries the compiler three times.
4. If all retries ICE and stdout/stderr are equivalent, it comments the diagnostic stream into the final report and appends command-line plus preprocessed source.

## State

Driver globals are the primary state model. Most functions mutate process-wide variables rather than passing explicit context objects.

Environment state:

- `env_manager::m_can_restore` determines whether `xput` saves old values. This matters for compare-debug/finalization paths outside the chunk.
- `env_manager::m_keys` stores old environment values in reverse-restore order.
- `xputenv` always goes through `env.xput`, so verbose logging and restoration behavior are centralized.

Option and input state:

- `switches` stores the driver-visible command line after language-specific rewriting and self-spec additions. Each switch records `part1`, optional arguments, liveness/ignore flags, validation status, known/unknown classification, and temporary ordering marks.
- `infiles` stores both real inputs and linker-only/artificial entries. Linker-only inputs use language `"*"`.
- `spec_lang` stores active `-x` language until changed; `last_language_n_infiles` is used to warn about a trailing `-x`.
- `have_c`, `have_o`, `have_E`, `output_file`, `totruncate_file`, `combine_inputs`, and `added_libraries` drive later compile/link decisions.
- Compare-debug state is split between `compare_debug`, `compare_debug_second`, `compare_debug_opt`, alternate switch arrays, and temp output files.

Path and multilib state:

- `exec_prefixes`, `startfile_prefixes`, and `include_prefixes` are sorted linked lists by priority, with `-B` prefixes first.
- `machine_suffix`, `just_machine_suffix`, `multilib_dir`, `multilib_os_dir`, and `multiarch_dir` affect every `for_each_path` traversal.
- `gcc_exec_prefix` starts as an environment/relocated prefix, then `set_up_specs` appends host/version/accelerator suffix for cpp/include use.
- `target_system_root` plus target sysroot suffixes control sysrooted startfile and header prefix insertion.

Spec expansion state:

- `argbuf` and `at_file_argbuf` are mutable global vectors reused for command expansion and spec-function argument evaluation. `eval_spec_function` saves/restores `argbuf` and the current obstack growing object.
- `arg_going`, `delete_this_arg`, `this_is_output_file`, `this_is_library_file`, `this_is_linker_script`, `input_from_pipe`, and `suffix_subst` are transient flags interpreted by `end_going_arg` and `give_switch`.
- `gcc_input_filename`, `input_file_number`, `input_basename`, `input_suffix`, `input_file_compiler`, and related lengths describe the current input while expanding per-file specs.
- `outfiles` is populated by `%w`, cleared by `%V`, and later consumed by `%o` and linker specs.

Temporary-file state:

- `temp_names` caches suffix-to-filename associations for `%g`, `%u`, `%U`, and `%j`.
- `always_delete_queue` contains files to remove on normal driver exit; `failure_delete_queue` contains files to remove on failure or fatal signal.
- `delete_temp_files` is registered with `atexit`, and fatal signal handling explicitly deletes both queues before re-raising.

Dump/save-temp naming state:

- `dumpdir`, `dumpbase`, `dumpbase_ext`, `dumpdir_length`, `dumpdir_trailing_dash_added`, `outbase`, and `outbase_length` jointly decide aux/dump output names for `%b`, `%B`, and temp-file substitutions.
- The state intentionally distinguishes primary outputs from aux/dump outputs and has special cases for linking, multiple inputs, empty `-dumpbase`, explicit `-dumpdir`, `-save-temps=obj`, and output names with removable executable suffixes.

Spec and compiler state:

- `specs` is a linked list over static, extra, and dynamic/user specs. `spec_list::alloc_p` determines whether the current string is owned and must be freed.
- `compilers` starts as a heap copy of `default_compilers` and can be extended by specs files.
- `processing_spec_function` blocks actual command execution while spec-function arguments are being evaluated.

## Dependencies

Internal GCC dependencies:

- Configuration and target macros come from `config.h`, `tm.h`, `configargs.h`, generated `specs.h`, multilib arrays, and many `#define` hooks such as `ASM_SPEC`, `LINK_SPEC`, `STARTFILE_PREFIX_SPEC`, `SYSROOT_SPEC`, `THREAD_MODEL_SPEC`, `OFFLOAD_TARGETS`, and default tool paths.
- Option decoding depends on generated `opts.h`/`cl_options`, `decode_cmdline_options_to_array`, `read_cmdline_option`, `global_options`, `global_options_set`, `common_handle_option`, `target_handle_option`, and option indices such as `OPT_*`.
- Diagnostics depend on `diagnostic.h`, `diagnostics/sink.h`, `opts-diagnostic.h`, `gcc-urlifier.h`, `global_dc`, `fatal_error`, `error`, `warning`, `inform`, and `fnotice`.
- Search path relocation depends on `prefix.h`, `make_relative_prefix`, `make_relative_prefix_ignore_links`, `update_path`, and `set_std_prefix`.
- Language-specific behavior depends on `lang_specific_driver`, `lang_specific_extra_outfiles`, and front-end-specific spec/language files included or linked elsewhere.
- Multilib behavior depends on generated `multilib_raw`, `multilib_matches_raw`, `multilib_exclusions_raw`, `multilib_reuse_raw`, `multilib_extra`, `multilib_options`, and later `set_multilib_dir`.
- Process execution and argv file handling depend on libiberty-style APIs including `pex_init`, `pex_run`, `pex_get_status`, `pex_get_times`, `pex_free`, `writeargv`, `expandargv`, and `make_temp_file`.
- String, vector, obstack, allocation, and filename helpers depend on GCC infrastructure: `vec`, `XNEW*`, `XRESIZEVEC`, `XCNEWVEC`, `XOBFINISH`, `concat`, `save_string`, `lbasename`, `lrealpath`, `filename_cmp`, `canonical_filename_eq`, and related macros.

External/system dependencies:

- POSIX-like file and process APIs: `open`, `read`, `close`, `stat`, `access`, `unlink`, `fopen`, `fclose`, `fgets`, `fputs`, `write`, `snprintf`, `signal`, `kill`, `getpid`, `time`, and optional `mmap`/`munmap`.
- Wait-status macros and signals: `WIFSIGNALED`, `WTERMSIG`, `WIFEXITED`, `WEXITSTATUS`, `SIGINT`, `SIGTERM`, optional `SIGHUP`, `SIGPIPE`, `SIGQUIT`, `SIGKILL`, and `SIGCHLD`.
- Optional host support for `personality(ADDR_NO_RANDOMIZE)` is used when retrying ICEs.
- Target/host suffix macros (`HOST_EXECUTABLE_SUFFIX`, `TARGET_EXECUTABLE_SUFFIX`, `TARGET_OBJECT_SUFFIX`) and path separator macros control portability.

## Risks And Edge Cases

- The file relies on extensive mutable global state. Reentrancy is limited; spec functions explicitly save and restore context, but most of the driver assumes a single active expansion/execution path.
- `env_manager::xput` passes the provided string to `putenv`, so callers must provide storage that remains live. Most visible callers use obstack/heap `concat` output; stack storage would be unsafe.
- `read_specs` is fatal on malformed specs and can recursively include specs files. It does not visibly protect against include cycles in this chunk.
- `for_each_path` considers textually different paths as distinct, so comments note duplicate avoidance is incomplete (`/usr/lib/../lib` versus `/usr/lib`).
- `find_a_file` uses `access` directly for absolute paths but `access_check` for prefixed executable lookup, so absolute executable-directory rejection differs slightly from prefix lookup behavior.
- `execute` mutates `argbuf` by inserting nulls at pipeline separators and appending a sentinel. Callers rely on `clear_args` after each command/spec phase.
- `-###` increments `execution_count` without running commands so downstream "unused input" diagnostics behave as if execution occurred.
- Signal handling deletes temp files then re-raises the signal. Any non-ordinary temp path is intentionally skipped by `DELETE_IF_ORDINARY`.
- Dump/save-temp naming is complex and highly order-sensitive. The large inline examples indicate many compatibility constraints around `-dumpdir`, `-dumpbase`, `-dumpbase-ext`, `-save-temps=*`, output file paths, linker output basenames, and compare-debug `.gk` suffixes.
- `set_source_date_epoch_envvar` intentionally uses `setenv` rather than `xputenv`, so this environment change survives later restoration.
- Unknown `-Wno-*` options are saved and delayed for compiler proper diagnostics, but other unknown options may only become accepted if specs validate them later.
- Offload option forwarding is intentionally limited to selected libraries and comments call out missing synthesized math-library cases from language-specific drivers.
- `handle_braces` and `process_brace_body` have strict syntax rules. Invalid combinations of ordered sets, disjunctions, suffix/spec-type atoms, negation, and `%*` substitutions are fatal.
- `give_switch` temporarily mutates switch argument strings when applying `suffix_subst`, then restores the dot. This assumes the saved argument memory is writable.
- ICE repro generation only supports cc1-style commands with a recognizable single output option and `-quiet`; it deliberately avoids preprocessor and timing-output cases.
- `files_equal_p` does not visibly check `fopen` failures before reading in this chunk, so callers assume the temp files were created successfully by earlier retry logic.
- The chunk ends inside `driver::putenv_COLLECT_GCC`, so the report cannot confirm the full function body or later environment/finalization sequencing from this range alone.

## Unresolved Cross-Chunk References

- `driver::putenv_COLLECT_GCC` continues after line 8746; the actual `COLLECT_GCC` value finalization is outside the requested range.
- `driver::maybe_putenv_COLLECT_LTO_WRAPPER`, `driver::maybe_putenv_OFFLOAD_TARGETS`, `driver::handle_unrecognized_options`, `driver::maybe_print_and_exit`, `driver::prepare_infiles`, `driver::do_spec_on_infiles`, `driver::maybe_run_linker`, `driver::final_actions`, `driver::detect_jobserver`, `driver::get_exit_code`, and `driver::finalize` are declared or called here but implemented later.
- `lookup_compiler`, `validate_switches`, `validate_all_switches`, `validate_switches_from_spec`, `default_arg`, `set_multilib_dir`, and `print_multilib_info` are declared here but not visible in this chunk.
- Most static spec function bodies are declared/registerd here but implemented later: `getenv_spec_function`, `if_exists*`, `sanitize_spec_function`, `replace_outfile_spec_function`, `remove_outfile_spec_function`, `version_compare_spec_function`, `include_spec_function`, `find_file_spec_function`, `find_plugindir_spec_function`, `print_asm_header_spec_function`, compare-debug spec functions, `pass_through_libs_spec_func`, `dumps_spec_func`, numeric comparison helpers, `find_fortran_preinclude_file`, and `join_spec_func`.
- `not_actual_file_p`, `convert_white_space`, `quote_spec`, and `quote_spec_arg` are declared in this chunk but implemented later.
- The behavior of `maybe_run_linker` is especially important to interpret `outfiles`, `link_command_spec`, `dumpdir` shortening, `COLLECT_GCC_OPTIONS`, `COMPILER_PATH`, `LIBRARY_PATH`, `use_ld`, `totruncate_file`, and final temp-file failure cleanup.
- Language-specific option rewriting through `lang_specific_driver` is external to this source chunk and may add inputs/libraries or rewrite decoded options before `process_command` stores switches.
- Target specs and generated macros included through `specs.h`, multilib arrays, `EXTRA_SPECS`, `EXTRA_SPEC_FUNCTIONS`, and target `*_SPEC` macros determine much of the runtime behavior but are build-configuration dependent.


### chunk_0e3b2a69444a_0002 lines 8747-11594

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

