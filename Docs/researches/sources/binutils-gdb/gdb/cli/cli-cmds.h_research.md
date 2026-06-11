# Research: sources/binutils-gdb/gdb/cli/cli-cmds.h

Source group: `group-000288-e69d3eb4facf`
Grouped report: `Docs/researches/groups/group-000288-e69d3eb4facf_research.md`

## `sources/binutils-gdb/gdb/cli/cli-cmds.h`
- Purpose: exported declarations for CLI command registries, selected command entry points, script-opening helpers, and shared `"with"` command logic.
- Important symbols/config: extern command-list globals, `max_user_call_depth`, `source_verbose`, `trace_commands`, `cd_command`, `quit_command`, `source_script`, `find_and_open_script`, `with_command_1`, `with_command_completer_1`, and `open_script`.
- Dependencies: `gdbsupport/filestuff.h` for `gdb_file_up`, `std::optional`, and completion types.
- Integration role: shared interface between the CLI command implementation and other GDB components such as `main.c`, `top.c`, and object-file code needing script lookup/open behavior.
- Risks/study notes: the header exposes a large amount of mutable global command-list state, so initialization order matters across translation units; `open_script` bundles both stream and resolved path, which is important because callers may need the real path rather than the user-typed name.
