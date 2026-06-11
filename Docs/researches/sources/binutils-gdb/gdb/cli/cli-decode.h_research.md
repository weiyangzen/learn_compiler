# Research: sources/binutils-gdb/gdb/cli/cli-decode.h

Source group: `group-000288-e69d3eb4facf`
Grouped report: `Docs/researches/groups/group-000288-e69d3eb4facf_research.md`

## `sources/binutils-gdb/gdb/cli/cli-decode.h`
- Purpose: private header for CLI command internals, defining `cmd_list_element` and the helper APIs used to build, decode, and describe commands.
- Important symbols/config: `cmd_types`, `cli_help_line_length`, `cmd_list_element` fields (`func`, `function.simple_func`, `subcommands`, `prefix`, `default_args`, `var`, `enums`, `aliases`, `suppress_notification`, hooks, deprecation flags), plus declarations for help/apropos, color parsing, and `cli_user_command_p`.
- Dependencies: public `command.h`, regex, script/completion infrastructure, intrusive-list support, buildargv support, and the `setting` abstraction via `command.h`-reachable types.
- Integration role: shared internal model for all CLI command nodes; `cli-decode.c` mutates/populates it, and many other CLI modules depend on it when registering commands or attaching context/completers.
- Risks/study notes: `cmd_list_element` mixes ownership flags, callbacks, intrusive alias membership, prefix-tree links, and optional setting metadata in one object, so lifetime rules are nontrivial; command-class “help topics” are represented by `func == nullptr`, which is subtle and affects lookup/help behavior.
