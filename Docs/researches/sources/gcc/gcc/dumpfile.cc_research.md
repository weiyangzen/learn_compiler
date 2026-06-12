# Research: sources/gcc/gcc/dumpfile.cc

## Purpose
`dumpfile.cc` implements GCC's dump infrastructure: stream management for `-fdump-*`, alternate `-fopt-info` output, structured dump emission through `dump_context`, pass/phase registration, filename generation, option parsing, and dump-related selftests.

## Important APIs/data structures
- Global stream state: `dump_file`, `dump_file_name`, `dump_flags`, plus internal `alt_dump_file`, `alt_flags`, and `pflags`.
- Static tables:
  - `dump_files[TDI_end]`: built-in dump phase registry.
  - `dump_options[]`: textual `-fdump-*` option decoding table.
  - `optinfo_verbosity_options[]`: `-fopt-info` verbosity decoding table.
  - `optgroup_options[]`: `-fopt-info` pass-group decoding table.
- `gcc::dump_manager`: implementation of registration, enablement, file naming, stream opening, option parsing, and late pass wiring.
- `dump_context` method implementations: optinfo lifecycle, scoped filtering, structured item emission, JSON writer handling.
- `dump_pretty_printer` implementation: custom formatting for `%C`, `%E`, `%G`, `%T`.
- Selftest scaffolding under `CHECKING_P`: `temp_dump_context`, dump verification helpers, and many unit-style checks embedded in the file.

## Control flow
There are two main execution paths.

1. Dump manager path:
   - Startup/registration uses `dump_manager::register_dumps`, `dump_register`, and `register_pass`.
   - Option handling runs through `dump_switch_p`, `dump_switch_p_1`, `parse_dump_option`, and `opt_info_switch_p`.
   - Active stream setup uses `dump_start`, `dump_finish`, and `dump_begin`; these open primary and alternate streams, set global flags, and update `dumps_are_enabled`.
   - Utility entry points such as `dump_function`, `dump_basic_block`, and `enable_rtl_dump_file` use those services.

2. Structured emission path:
   - Public `dump_*` functions assert `dump_enabled_p()` and delegate into `dump_context`.
   - `dump_context` prints location prefixes immediately to pass/alternate/selftest destinations and accumulates `optinfo_item`s into pending `optinfo` objects for deferred optimization-record output.
   - `dump_printf_va` routes formatted messages through `dump_pretty_printer`, whose custom token printer emits typed items and merges adjacent textual fragments.
   - Scope helpers `begin_scope`/`end_scope` adjust priority filtering and emit dedicated scope records.

Filtering is handled by `apply_dump_filter_p`, which combines explicit `MSG_*` bits with implicit priority derived from scope depth.

## Dependencies
- Core GCC infrastructure: `options.h`, `tree.h`, `gimple.h`, `rtl.h`, `context.h`, `langhooks.h`, `tree-pass.h`, `cgraph.h`.
- Printing and diagnostics: `gimple-pretty-print.h`, `pretty-print-format-impl.h`, `diagnostic-core.h`.
- Structured optinfo output: `optinfo.h`, `dump-context.h`, `optinfo-emit-json.h`.
- Helpers for filenames and user feedback: `stringpool.h`, `spellcheck.h`.
- Selftest support: `selftest.h`.

## Integration points
- This file backs the public declarations in `dumpfile.h`.
- It bridges classic pass dump streams, `-fopt-info` output, and optimization-record JSON emission.
- Language hooks can register extra dump phases through `lang_hooks.register_dumps`.
- Newly added backend/plugin passes are integrated through `dump_manager::register_pass`, which propagates aggregate `dump-all` and saved `-fopt-info` settings.
- Selftests in this file exercise the same path used by production dumping, especially via `temp_dump_context`.

## Risks
- The implementation relies on mutable global stream/flag state; ordering bugs around `set_dump_file`, `set_alt_dump_file`, and optinfo flushing would be easy to introduce.
- `dump_begin` and `dump_start` intentionally support different usage styles; changes must not break append/truncation semantics or part-numbered dumps.
- The custom pretty-printer token pipeline is subtle; a regression there could silently lose metadata while preserving visible text.
- `-fopt-info` filename conflict handling is intentionally conservative and global (`file_seen`), so changes can affect cross-pass diagnostics.
- Registration/numbering invariants between built-in dumps and dynamically registered passes are partially enforced only by assertions.

## Test/build signals
- `CHECKING_P` selftests are embedded directly in the file and exercise dump text, item kinds, location capture, filter behavior, and optinfo kind mapping.
- Format checking is enforced by the annotated dump APIs and by custom format decoder support for `%C/%E/%G/%T`.
- The file contains many assertion-backed invariants (`gcc_assert`) around pass registration, option parsing, item ownership, and format handling.
- Successful builds require synchronization between the option/phase enums in `dumpfile.h` and the static tables defined here; comments explicitly mark those coupling points.
