# Research: sources/binutils-gdb/gold/options.h

Source group: `group-000439-e35bece8a621`
Grouped report: `Docs/researches/groups/group-000439-e35bece8a621_research.md`

## `sources/binutils-gdb/gold/options.h`
- Purpose: central declaration layer for gold’s command-line model. It defines the option schema, parsing hooks, position-dependent option snapshots, and the typed representation of command-line inputs (`Command_line`, `General_options`, `Input_arguments`).
- Important symbols/configuration:
  - `Incremental_disposition` and `General_options::Incremental_mode` encode incremental-link policy at both per-file and whole-link levels.
  - `namespace options` provides primitive parsers (`parse_bool`, `parse_uint64`, `parse_choices`, etc.), `One_option` metadata, and `Struct_var`/`Struct_special` polymorphic parse dispatch.
  - Macro family `DEFINE_*` generates option storage, accessors, help metadata registration, user-set tracking, aliases, and special callbacks. This is the core metaprogramming mechanism for the huge option table in `General_options`.
  - `Search_directory` tracks search-path entries plus sysroot semantics (`put_in_sysroot_`, `is_in_sysroot_`).
  - `Position_dependent_options` intentionally copies only flags whose meaning depends on command position: `as_needed`, `Bdynamic`, input `format_enum`, `whole_archive`, incremental disposition.
  - `Input_file_argument`, `Input_argument`, `Input_file_group`, `Input_file_lib`, and `Input_arguments` model plain files, `-l` libraries, searched files, `--start-group/--end-group`, and `--start-lib/--end-lib`.
- Dependencies:
  - Uses `elfcpp.h` for ELF enums/types like `elfcpp::STV`.
  - Uses `script.h` for `Script_options` and `Version_script_info`.
  - Forward-depends on linker subsystems such as `Plugin_manager`, `Target`, `Script_info`.
  - Depends on `Unordered_set`, `N_`, `gold_assert`, etc., from wider gold headers not shown here.
- Integration role:
  - This header is effectively the ABI between command-line parsing and the rest of the linker. Other subsystems query `General_options` for finalized booleans/enums/paths and inspect `Input_arguments` to drive object loading and archive/group semantics.
  - `Command_line::process`/`process_one_option` are the entry points that connect argv parsing to option state, linker scripts, and input-file lists.
- Risks:
  - Heavy macro generation makes behavior non-local; adding/changing an option can silently affect help output, aliases, defaults, and parsing semantics.
  - `One_option` self-registration in constructors implies static-init ordering sensitivity.
  - Position-dependent behavior is manual: the comment explicitly warns new options may also need adding to `Position_dependent_options`.
  - Many options are represented as strings first and decoded later in `finalize()`, so invalid values may survive initial parse and fail downstream.
- Study notes:
  - Read `DEFINE_var` first, then `DEFINE_bool`, `DEFINE_enum`, `DEFINE_special`; most of the file becomes legible after that.
  - Track “special” options separately: they bypass generic storage and call `General_options::parse_*`.
  - The most important nontrivial semantics here are sysroot-aware search paths, incremental linking state, section-start overrides, plugin accumulation, and command-position snapshots.
