# Research: sources/binutils-gdb/gold/options.cc

Source group: `group-000438-f39f2536d2b0`
Grouped report: `Docs/researches/groups/group-000438-f39f2536d2b0_research.md`

## `sources/binutils-gdb/gold/options.cc`
Purpose: command-line option registration, parsing, normalization, and semantic validation for gold, including input grouping/library semantics and plugin/sysroot/library-path setup.

- Important symbols/config:
  - Option registry state in `namespace options`: `ready_to_register`, `registered_options`, `long_options`, `short_options`.
  - Parsing helpers: `parse_long_option`, `parse_short_option`, `parse_bool`, `parse_uint`, `parse_choices`, etc.
  - High-level entry points: `Command_line::process`, `General_options::finalize`.
  - Behavioral handlers: `parse_help`, `parse_version`, `parse_library`, `parse_plugin`, `parse_R`, `parse_section_start`, `parse_push_state`, `parse_pop_state`, group/lib delimiters, and many mode setters.
- Dependencies: `options.h` declarations/macros, scripts via `script.h`, target enumeration via `target-select.h`, plugins via `plugin.h`, demangling via `libiberty`, filesystem/sysroot helpers via `filenames.h`, `stat`, and build-time config macros like `ENABLE_THREADS`, `ENABLE_PLUGINS`, `TARGET_SYSTEM_ROOT`, `LIB_PATH`.
- Integration role:
  - Option objects self-register during static construction; `Command_line` uses the registry to parse argv and build `Input_arguments`.
  - `General_options::finalize` converts raw flags/strings into normalized enums and rejects incompatible linker modes before the main link pipeline runs.
  - `Input_arguments` manages plain files plus GNU ld-style `--start-group/--end-group` and `--start-lib/--end-lib`.
- Behavior highlights:
  - Supports mixed long/short/`-z` option syntax, optional arguments, and script-driven options like `--dynamic-list` and `--version-script`.
  - Normalizes derived behaviors such as strip mode ordering, `-shared`/`-pie`/`-static` incompatibilities, demangling defaults, thread-count propagation, `-M` => `-Map -`, and sysroot-adjusted library paths.
  - Incremental-link mode gets extensive policy checks and can silently disable unsupported optimizations like GC/ICF/compressed-debug output with warnings.
- Risks:
  - Registration relies on static initialization order discipline managed by `ready_to_register`; the pattern is intentional but subtle.
  - Parsing is permissive in GNU-compatible places (`-R` meaning rpath-or-just-symbols, one- vs two-dash aliases) and fatal elsewhere, so small syntax differences can change semantics sharply.
  - `finalize` is policy-dense; later code assumes its invariants, especially around incremental mode, plugins, threading, and path normalization.
- Study notes:
  - Read `Command_line::process_one_option`, then `parse_long_option`/`parse_short_option`, then `General_options::finalize`.
  - This file is the authoritative place for gold’s user-visible option compatibility matrix among the provided sources.
