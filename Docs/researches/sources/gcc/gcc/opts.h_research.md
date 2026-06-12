# Research: sources/gcc/gcc/opts.h

## Purpose
`opts.h` is the public contract for GCC's command-line option system. It defines the metadata structures used to describe options and enums, the decoded-option transport format, callback interfaces for option handlers, exported parsing/finalization APIs, and helper declarations shared by drivers, front ends, and target code.

## Important APIs/data structures
- `enum cl_var_type`: describes how an option maps to storage, including integer, boolean equality/bit tests, string, enum, and deferred-vector forms.
- `enum cl_enum_var_value`: distinguishes normal enums from `EnumSet` and `EnumBitSet` encodings.
- `struct cl_option`: core generated metadata for each option, including spelling, help text, aliasing, argument mode, flags, target field offset, enum binding, value semantics, and range info.
- `struct cl_var`: exported variable metadata for plugins when enabled.
- `struct cl_option_state`: generic snapshot of an option's underlying bytes for state comparison.
- `struct cl_enum_arg` and `struct cl_enum`: describe enumerated option arguments, storage size, and set/get helpers.
- `struct cl_decoded_option`: canonical transport object produced by command-line decoding; carries option index, original/canonical spellings, parsed value, mask, warnings, and error bits.
- `struct cl_deferred_option`: compact representation for options handled after the main pass.
- `struct cl_option_handler_func` and `struct cl_option_handlers`: callback registry used by the option-decoding pipeline, including unknown-option handling, wrong-language handling, target override hook, and up to three handler entries.
- Macros and flags:
  - `CL_*` option-class and attribute flags.
  - `CL_ERR_*` decode error flags.
  - `SET_OPTION_IF_UNSET` and `OPTION_SET_P` convenience macros for defaulting against `opts_set`.
- Extern tables and symbols:
  - `cl_options`, `cl_options_count`
  - `cl_enums`, `cl_enums_count`
  - `lang_names`, `cl_lang_count`
  - `sanitizer_opts`, `zero_call_used_regs_opts`
  - `help_option_arguments`, `opts_obstack`, input filename globals, and stack-limit globals.

## Control flow
- Decode flow starts with `decode_cmdline_options_to_array` or `decode_cmdline_options_to_array_default_mask`, which produce arrays of `cl_decoded_option`.
- Option state is initialized with `init_options_once`, `init_opts_obstack`, and `init_options_struct`.
- `decode_options` is the main processing entry point: it consumes decoded options, `gcc_options`/`opts_set`, a source location, diagnostics context, and a target override hook.
- Individual options can be processed through `read_cmdline_option`, `set_option`, `handle_generated_option`, `control_warning_option`, `common_handle_option`, and `target_handle_option`.
- After parsing, clients finalize and validate with `finish_options` and `diagnose_options`.
- Help and reporting paths expose `print_help`, `write_langs`, `print_ignored_options`, `gen_command_line_string`, `gen_producer_string`, `get_option_url_suffix`, and misspelling helpers.
- Specialized parsers (`parse_sanitizer_options`, `parse_no_sanitize_attribute`, `parse_and_check_align_values`, `parse_and_check_patch_area`, collect-options helpers) fit into that main pipeline rather than defining an alternate one.

## Dependencies
- Includes `rich-location.h`, `obstack.h`, and `flag-types.h`.
- Depends on externally defined/generated entities such as `gcc_options`, `cl_optimization`, `location_t`, `diagnostics::context`, `sanitize_code_type`, `label_text`, `auto_vec`, and the generated `OPT_*` option space.
- Plugin-related exposure of `cl_vars` is conditional on `ENABLE_PLUGIN`.

## Integration points
- `opts.cc` is the primary implementation unit for many declarations in this header.
- Front ends, the GCC driver, and target-specific option code depend on `decode_options`, `common_handle_option`, `target_handle_option`, and `finish_options`.
- Diagnostic code uses `get_option_url_suffix`, warning-control functions, and decoded-option metadata.
- Specs/driver-style processing integrates through `switchstr`, collect-options helpers, and the `generate_option`/`generate_option_input_file` APIs.
- Plugin builds can inspect exported variable metadata through `cl_vars`.

## Risks
- `struct cl_option` and `struct cl_decoded_option` are high-fanout ABI-like structures inside GCC; field changes ripple through generated tables, decode logic, diagnostics, and driver/spec handling.
- The `flag_var_offset`/`var_offset` model encodes storage layout by offset into `gcc_options`; mismatches between generated metadata and struct layout would be catastrophic.
- Error handling is split between decode-time `CL_ERR_*` flags and later semantic validation in implementation code, so callers must not assume a decoded option is already semantically valid.
- `cl_option_handlers` allows multiple callbacks with masks; incorrect mask setup can silently bypass intended handlers.
- Macros such as `OPTION_SET_P` depend on a specific naming convention (`x_` fields inside `gcc_options` and `global_options_set`), so they are tightly coupled to surrounding generated code.

## Test/build signals
- This header exposes selftest-relevant declarations (`get_option_url_suffix`, enum metadata tables, helper APIs) that are exercised by `opts.cc` selftests.
- Conditional declarations for plugins (`ENABLE_PLUGIN`) and the presence of generated option tables are clear build signals that consumers must be compiled in the same configuration as the option metadata.
