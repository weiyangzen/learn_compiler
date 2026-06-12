# Research: sources/gcc/gcc/opts-diagnostic.h

## Purpose
`opts-diagnostic.h` declares the option-to-diagnostics bridge for GCC. It defines the option-id manager types used by diagnostics to query option names, URLs, and enablement, and it declares handlers for diagnostic sink output options.

## Important APIs/data structures
- `gcc_diagnostic_option_id_manager` extends `diagnostics::option_id_manager` and declares `get_option_url`.
- `compiler_diagnostic_option_id_manager` extends that base with `option_enabled_p` and `get_option_name`, storing a diagnostics context reference plus an opaque options pointer.
- `gcc_extension_factory` is an abstract factory for sink extensions, with the global `singleton` pointer.
- Function declarations: `handle_OPT_fdiagnostics_add_output_`, `handle_OPT_fdiagnostics_set_output_`, and `get_diagnostic_file_output_basename`.

## Control flow
- The header contains constructors and declarations only.
- The implied runtime flow is: diagnostics code asks an option-id manager for URL/name/enablement, and option-processing code invokes the `handle_OPT_*` functions when sink-output options are seen.

## Dependencies
- Includes `diagnostics/sink.h`.
- Depends on diagnostics framework types such as `diagnostics::option_id_manager`, `diagnostics::context`, `diagnostics::kind`, `diagnostics::sink::extension`, and GCC types such as `gcc_options` and `location_t`.

## Integration points
- `compiler_diagnostic_option_id_manager::option_enabled_p` is implemented in `sources/gcc/gcc/opts-common.cc`.
- The sink-output handlers and `gcc_extension_factory::singleton` are implemented in `sources/gcc/gcc/opts-diagnostic.cc`.
- `get_option_url` and `get_option_name` are declared here but their implementations are outside the listed subset, so this file is the visible contract rather than the full behavior.

## Risks
- Splitting the manager implementation across files means interface drift is possible if declarations and implementations are changed independently.
- The opaque `void *m_opts` in `compiler_diagnostic_option_id_manager` keeps the interface flexible but weakens type safety.
- URL/name behavior depends on generated option metadata and helper functions outside this header.

## Test/build signals
- Build signal is successful linkage of all declared virtual overrides and handlers.
- Behavior is indirectly tested by diagnostic formatting, option URL emission, and sink-output option tests rather than by header-local tests.
