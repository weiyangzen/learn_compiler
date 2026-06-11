# Research: sources/binutils-gdb/gdb/cli/cli-interp.h

Source group: `group-000288-e69d3eb4facf`
Grouped report: `Docs/researches/groups/group-000288-e69d3eb4facf_research.md`

## `sources/binutils-gdb/gdb/cli/cli-interp.h`
- Purpose: declaration of the console-like interpreter base shared by CLI and TUI.
- Important symbols/config: `cli_interp_base` virtual overrides for prompting, command editing support, signal/exit/stop/context-change notifications, and `should_print_stop_to_console`.
- Dependencies: interpreter base class from `interps.h`, plus forward use of `gdb_signal`, `bpstat`, `thread_info`, and selection enums from included/interacting runtime headers.
- Integration role: defines the observer-facing interface implemented in `cli-interp.c` and reused by console-capable interpreters.
- Risks/study notes: the class is intentionally narrow; most behavior lives in the `.c` file. The exported stop-printing helper is part of the policy surface and is likely important when other interpreters decide whether to echo events to a console.
