# Research: sources/binutils-gdb/gprofng/src/Command.cc

Source group: `group-000464-3365febaddf6`
Grouped report: `Docs/researches/groups/group-000464-3365febaddf6_research.md`

## `sources/binutils-gdb/gprofng/src/Command.cc`
- Purpose: central command registry/parser/help generator for the `er_print` command language.
- Important symbols: `cmd_lst[]` is the authoritative command table; `get_command()` performs prefix matching with ambiguity detection and special handling for `-version`, `-help`, comments, stdin, and `-whoami=`; `print_help()` and `fmt_help()` render usage text; `init_desc()` lazily populates human-readable descriptions/headers.
- Dependencies: `Command.h` enums/table types, `DbeSession` for index-object-name lookup fallback, and `StringBuilder` for help formatting.
- Integration role: all textual command entry points depend on this file to translate tokens into `CmdType` values and expected argument counts.
- Risks: `CmdType` and `cmd_lst[]` must stay manually synchronized; prefix matching is permissive by design, so additions can create new ambiguities; global static description/header pointers are lazily initialized and not concurrency-safe.
- Study notes: the command list ordering matters semantically, not just cosmetically: help output stops at `HELP` or `HHELP`, and parser recognition stops at `LAST_CMD`.
