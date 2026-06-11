# Research: sources/binutils-gdb/sim/common/sim-options.c

Source group: `group-000601-214b9dca69e1`
Grouped report: `Docs/researches/groups/group-000601-214b9dca69e1_research.md`

## `sources/binutils-gdb/sim/common/sim-options.c`
- Purpose: central option/command parsing, help/version output, environment-variable injection, and command completion/matching.
- Important symbols: `sim_add_option_table`, `standard_options`, `standard_option_handler`, `sim_parse_args`, `sim_print_help`, `sim_print_version`, `sim_args_command`, `find_match`, `dup_arg_p`.
- Dependencies: getopt, BFD arch/target lists, libiberty argv helpers, simulator state/config, I/O layer.
- Integration role: unifies module-added option tables and CPU-specific options into both standalone CLI parsing and GDB-side command parsing.
- Risks: heavily stateful parsing; duplicate-option suppression is name-based and order-sensitive; command matching supports hyphen splitting and CPU prefixes, which is flexible but nontrivial to reason about.
- Study notes: this file explains most user-visible simulator CLI behavior, including how target program argv/env are separated from simulator options.
