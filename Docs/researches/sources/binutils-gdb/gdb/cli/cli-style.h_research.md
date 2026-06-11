# Research: sources/binutils-gdb/gdb/cli/cli-style.h

Source group: `group-000289-985783d0fdab`
Grouped report: `Docs/researches/groups/group-000289-985783d0fdab_research.md`

## `sources/binutils-gdb/gdb/cli/cli-style.h`
- Purpose: declares the CLI styling API and exported style objects.
- Important symbols: `cli_style_option` encapsulates a named style with observable changes and command-registration support; exported globals include `file_name_style`, `function_name_style`, `address_style`, `command_style`, disassembler styles, TUI border styles, and `line_number_style`; `scoped_disable_styling` temporarily suppresses styling without changing user settings.
- Dependencies: requires `ui-file.h`, `command.h`, and `observable.h`.
- Integration role: lets unrelated modules depend only on the style interface and shared style singletons instead of knowing about the style command tree implementation.
- Risks: `cli_style_option::name()` returns mutable raw `const char *` storage owned elsewhere; command lists stored inside each style object are initialized only after `add_setshow_commands`.
- Study notes: style objects expose both `set_list()` and `show_list()` so other code can register aliases or nested subcommands under an existing style subtree.
