# Research: sources/binutils-gdb/gdb/macrocmd.c

Source group: `group-000327-8034c87e7a31`
Grouped report: `Docs/researches/groups/group-000327-8034c87e7a31_research.md`

## `sources/binutils-gdb/gdb/macrocmd.c`
- Purpose: CLI frontend for macro inspection and user-defined macro management.
- Important symbols: `macro_expand_command`, `macro_expand_once_command`, `info_macro_command`, `info_macros_command`, `macro_define_command`, `macro_undef_command`, `macro_list_command`, `print_macro_definition`, `show_pp_source_pos`.
- Command set: adds `macro` prefix commands plus `info macro` and `info macros`; supports expansion, one-step expansion request, definition lookup, defining/undefining user macros, and listing user macros.
- Scope handling: all read-only commands resolve a `macro_scope` via `default_macro_scope` or `sal_macro_scope`, then query macro tables through `macroscope`/`macrotab`.
- Dependencies: macro parser/expander (`macroexp.h`), macro table APIs, source-location decoding, CLI command registration, styled output.
- Integration role: user-visible interface layer above the macro engine and scope resolver.
- Risks: `macro expand-once` is exposed here but backend support is unimplemented in `macroexp.c`; option parsing for `info macro` is manual and intentionally permissive with `--`.
- Study notes: this file is thin; most behavior lives in `macroexp.c` and `macroscope.c`.
