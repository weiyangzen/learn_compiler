# Research: sources/gcc/gcc/opts-diagnostic.cc

## Purpose
`opts-diagnostic.cc` implements the runtime handling for `-fdiagnostics-add-output=` and `-fdiagnostics-set-output=`. It parses output-spec strings, constructs diagnostic sinks, applies GCC-specific extensions, and chooses a stable basename for sink output files.

## Important APIs/data structures
- Internal helper classes are `gcc_extra_keys` and `opt_spec_context`.
- Main entry points are `handle_OPT_fdiagnostics_add_output_`, `handle_OPT_fdiagnostics_set_output_`, and `get_diagnostic_file_output_basename`.
- `gcc_extension_factory::singleton` is the extension hook used to add GCC-only sink features such as CFG attachments.

## Control flow
- `try_to_make_sink` constructs an `opt_spec_context`, parses the unparsed spec, creates a sink, stamps the main input filename, and optionally adds GCC-specific extensions.
- `handle_OPT_fdiagnostics_add_output_` logs the request and appends the new sink to the diagnostic context.
- `handle_OPT_fdiagnostics_set_output_` follows the same path but replaces the active sink.
- `get_diagnostic_file_output_basename` prefers `dump_base_name`, prepending the dump directory if `finish_options` has not done so yet, and otherwise falls back to `main_input_basename`.

## Dependencies
- Depends on diagnostics infrastructure (`diagnostic.h`, `diagnostics/output-spec.h`, `diagnostics/sink.h`, logging, SARIF support) plus `opts.h`, `options.h`, and tree-diagnostic sink extensions.
- Uses `line_table`, `maybe_prepend_dump_dir_name`, and option fields from `gcc_options`.

## Integration points
- Called from option-handling paths when the corresponding diagnostic options are processed.
- The URL/name/id management contracts are declared in `sources/gcc/gcc/opts-diagnostic.h`, while sink creation here provides the output backend side.
- `gcc_extension_factory` lets target/frontend-specific code add richer sink extensions without changing parsing logic.

## Risks
- Output-spec parsing is delegated, so failures depend on correct propagation of context, location, and extra key handling.
- Basename computation intentionally works before `finish_options`; that flexibility is useful but creates ordering sensitivity.
- Extension injection is optional and global through a singleton, so initialization order matters.

## Test/build signals
- No local selftests appear in this file.
- Runtime signals are exercised by diagnostics-output option tests, especially SARIF/HTML/output redirection behavior and dump-dir interactions.
