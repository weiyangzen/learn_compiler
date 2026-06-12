# Research: sources/gcc/gcc/opts-global.cc

## Purpose
`opts-global.cc` contains compiler-side option processing that depends on global frontend state and therefore is not shared with the driver. It initializes diagnostics/options, builds default handler sets, processes decoded command-line options, tracks input files, buffers ignored warning-negation options, and executes deferred common/dump option actions.

## Important APIs/data structures
- Key APIs are `write_langs`, `print_ignored_options`, `init_options_once`, `decode_cmdline_options_to_array_default_mask`, `set_default_handlers`, `decode_options`, `handle_common_deferred_options`, and `handle_deferred_dump_options`.
- Internal helpers include `complain_wrong_lang`, `unknown_option_callback`, `lang_handle_option`, `add_input_filename`, and `read_cmdline_options`.
- Global state includes `ignored_options`, `in_fnames`, `num_in_fnames`, `initial_lang_mask`, `opt_fstack_limit_symbol_arg`, and `opt_fstack_limit_register_no`.

## Control flow
- `init_options_once` captures the language mask, initializes diagnostic formatting/URLs, and refreshes output sinks.
- `decode_options` installs default handlers, applies default optimization settings, reads the decoded command-line vector, finalizes options, and optionally prints help output.
- `read_cmdline_options` iterates decoded options, handling input files specially before delegating to `read_cmdline_option`.
- Deferred options are stored elsewhere and later executed by `handle_common_deferred_options` and `handle_deferred_dump_options` once more subsystems are initialized.

## Dependencies
- Depends on `opts.h`, `flags.h`, `langhooks.h`, diagnostics, dump/output infrastructure, plugins, ASan, file-prefix maps, and global compiler context.
- Runtime parsing and handler dispatch are delegated to helpers implemented in `sources/gcc/gcc/opts-common.cc`.

## Integration points
- This file wires `opts-common.cc` parsing into frontend/global state.
- Deferred actions connect options to plugins, debug counters, pass enable/disable, random seeds, stack limits, sanitizer sections, prefix maps, and dump activation.
- Diagnostics initialization here complements sink-specific logic in `sources/gcc/gcc/opts-diagnostic.cc`.

## Risks
- The split between immediate option handling and deferred actions means ordering is critical.
- Unknown `-Wno-*` options are buffered and only reported later if needed, which is intentional but easy to misread during debugging.
- Several functions assert they are operating on `global_options`/`global_dc`, so reuse in non-global contexts is constrained.

## Test/build signals
- No local selftests are present.
- Signals come from successful frontend startup, correct diagnostics initialization, command-line processing tests, plugin option handling, and deferred dump/opt-info behavior.
