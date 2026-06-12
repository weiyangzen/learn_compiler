# Research: sources/gcc/gcc/c-family/c-opts.cc

## Purpose

`c-opts.cc` is the C-family front-end’s option orchestration layer. It creates and configures the integrated preprocessor, accepts or defers command-line options, derives language-standard defaults, wires libcpp callbacks, prepares preprocessing or parsing, and performs shared end-of-compilation cleanup such as dependency emission and output stream closure.

## Important APIs and Data Structures

- `cpp_options *cpp_opts`: process-wide handle to libcpp option state used throughout initialization and later option sanitation.
- `deferred_opt` and `deferred_opts[]`: ordered storage for options whose meaning depends on later state, especially `-D`, `-U`, `-A`, `-include`, `-imacros`, and dependency targets.
- File/output globals such as `this_input_filename`, `out_fname`, `out_stream`, `deps_file`, `fdeps_file`, `sysroot`, `iprefix`, and `imultilib`: these carry state from option parsing into preprocessing/parsing and finalization.
- `c_common_init_options`, `c_common_handle_option`, `c_common_post_options`, `c_common_init`, `c_common_parse_file`, and `c_common_finish`: the major lifecycle entry points for the front end.
- `c_finish_options()`: late preprocessor bootstrap that injects builtins, applies deferred definitions/assertions, processes `-imacros`, and starts `-include` handling.
- `push_command_line_include()` plus `cb_file_change()`: a small state machine for staged implicit includes and PCH save points.
- Standard-selection helpers such as `set_std_c23`, `set_std_c2y`, `set_std_cxx20`, and `set_std_cxx26`: these synchronize libcpp language mode, global dialect flags, and `lang_hooks.name`.

## Control Flow

1. `c_common_init_options` allocates `deferred_opts`, creates `parse_in` with `cpp_create_reader`, binds the primary diagnostic callback, and installs default language modes (`gnu23` for C, `gnu++20` for C++).
2. `c_common_handle_option` processes each decoded option. Immediate options mutate `cpp_opts` or global flags in place, while order-sensitive options are appended to `deferred_opts`.
3. `c_common_post_options` canonicalizes filenames, imports dependency settings from environment variables if needed, applies deferred dependency targets, sanitizes preprocessor flags, registers include chains, derives many warning and dialect defaults, opens preprocess-only output streams, and wires preprocessor callbacks.
4. `cpp_post_options`, `diagnostic_initialize_input_context`, and `cpp_read_main_file` then finalize libcpp state and load the main source.
5. `c_common_init` completes initialization that depends on built type nodes, initializes iconv and pragmas, and either runs preprocess-only execution immediately or leaves the compiler ready for parsing.
6. `c_common_parse_file` loops over input files, running `c_finish_options`, dump setup, `pch_init`, scope management, `c_parse_file`, and per-file cleanup.
7. `c_common_finish` flushes libcpp, writes dependency and structured dependency outputs, and closes any output streams.

## Dependencies

- Libcpp and include-path machinery: `cpp_create_reader`, `cpp_post_options`, `cpp_read_main_file`, `cpp_define`, `cpp_push_include`, `register_include_chains`, `mkdeps`.
- Diagnostics infrastructure: `diagnostic_initialize_input_context`, `c_diagnostic_text_finalizer`, `virt_loc_aware_text_finalizer`.
- Front-end hooks and global option state: `lang_hooks`, `global_options`, `global_options_set`, `c_cpp_builtins`, `init_c_lex`.
- PCH and pragma support through `c-pragma.h` and `c-pch.cc` entry points such as `c_common_no_more_pch` and `pch_init`.
- Plugins and dump infrastructure: `PLUGIN_INCLUDE_FILE`, `dump_start`, `dump_finish`.

## Integration Points

- Feeds libcpp with language mode, charset, dependency, macro, include, and diagnostics settings shared by C, C++, ObjC, and ObjC++.
- Calls generated option handlers such as `C_handle_option_auto` and `CXX_handle_option_auto`, making this file the bridge between generic decoded options and language-specific option variables.
- Coordinates preprocessor callbacks (`cb_file_change`, `cb_dir_change`) with plugin notification and preinclude/PCH sequencing.
- Initializes builtins and command-line definitions before parsing so later semantic code sees the expected macro and builtin environment.
- Supplies dependency and structured-dependency outputs that external build systems consume.

## Risks

- The file is highly stateful: global filenames, output streams, include cursors, deferred options, and dialect flags all evolve across phases, so ordering bugs are easy to introduce.
- Deferred option handling is intentionally selective; adding a new option in the wrong phase can change semantics for command-line definitions, includes, or dependency targets.
- Preprocess-only, preprocessed-input, PCH generation, and normal compilation each take different paths; regressions often affect only one mode.
- Standard-selection helpers mutate multiple flags at once. Missing one flag update can leave libcpp and the front end disagreeing about language semantics.
- Dependency output can be redirected to stdout or files shared with normal output; the code guards several collisions, but stream-management mistakes are high impact.

## Test/Build Signals

- The file contains no local selftests; its validation is primarily through end-to-end compiler behavior.
- It emits many explicit diagnostics for invalid option combinations, such as incompatible dependency modes, unsupported ABI versions, or preprocess/PCH restrictions.
- Build-system-facing signals include `-M*`, `-fdeps-*`, `DEPENDENCIES_OUTPUT`, and `SUNPRO_DEPENDENCIES`.
- Runtime success signals include successful `cpp_read_main_file`, stream opening, and `cpp_finish`; failures are generally escalated with `fatal_error`.
