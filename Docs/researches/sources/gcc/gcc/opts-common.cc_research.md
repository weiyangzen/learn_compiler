# Research: sources/gcc/gcc/opts-common.cc

## Purpose
`opts-common.cc` is the main runtime implementation of GCC option decoding and state mutation. It parses raw argv tokens into `cl_decoded_option` records, canonicalizes aliases/negations/arguments, prunes canceled options, reports option errors, updates `gcc_options`, and exposes helper queries used by diagnostics and other subsystems.

## Important APIs/data structures
- Core decoding/query APIs: `find_opt`, `decode_cmdline_option`, `decode_cmdline_options_to_array`, `read_cmdline_option`, `handle_generated_option`, `generate_option`, `generate_option_input_file`, `set_option`, `option_flag_var`, `option_enabled`, `get_option_state`, and `control_warning_option`.
- Utility/state structures: `option_map`, `opts_obstack`, `cl_decoded_option`, `cl_option`, `cl_enum`, and `cl_option_handlers`.
- Also implements `compiler_diagnostic_option_id_manager::option_enabled_p`.
- The bottom of the file implements `jobserver_info` methods declared in `sources/gcc/gcc/opts-jobserver.h`.

## Control flow
- Raw argv is converted by `decode_cmdline_options_to_array`, which treats files specially, rewrites `--param`, expands `-fdiagnostics-plain-output`, and delegates per-token parsing to `decode_cmdline_option`.
- `decode_cmdline_option` handles prefix remapping, alias expansion, joined/separate args, numeric/enum parsing, language validation, and canonical-option reconstruction.
- `prune_options` removes superseded options and front-loads a few diagnostics-related switches so they take effect early.
- `read_cmdline_option` performs diagnostics, then dispatches through `handle_option`, which mutates `gcc_options` via `set_option` and calls registered handlers.
- `control_warning_option` is a specialized path for warning-control options such as `-Werror=` and pragmas.

## Dependencies
- Includes generated metadata from `opts.h` and `options.h`, plus diagnostics, spellchecking, and `opts-jobserver.h`.
- Relies on generator outputs from `sources/gcc/gcc/opth-gen.awk` and `sources/gcc/gcc/optc-gen.awk`, especially `cl_options`, `cl_enums`, option indices, and language masks.

## Integration points
- This is the runtime consumer of the generated option tables.
- `sources/gcc/gcc/opts-global.cc` uses its decode/read helpers to process the compiler command line.
- Diagnostics integrate through warning classification, option enablement queries, and manager hooks.
- The embedded `jobserver_info` implementation ties option-layer utilities to GNU make jobserver coordination.

## Risks
- The decoding logic is intentionally subtle: back-chains, alias rules, negation handling, enum-set semantics, and pruning all have global behavioral impact.
- `opts_obstack` stores persistent strings used throughout compilation; misuse can create lifetime or memory-growth issues.
- Early special-casing of a few diagnostics options changes observable ordering semantics and must stay synchronized with diagnostics behavior.

## Test/build signals
- No dedicated selftests are present, but this file is heavily exercised by virtually all command-line parsing and diagnostic-option tests.
- Successful bootstrap and command-line regression coverage are strong signals because this source sits on the critical path for every frontend invocation.
