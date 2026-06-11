# Research: sources/binutils-gdb/gdb/cli/cli-interp.c

Source group: `group-000288-e69d3eb4facf`
Grouped report: `Docs/researches/groups/group-000288-e69d3eb4facf_research.md`

## `sources/binutils-gdb/gdb/cli/cli-interp.c`
- Purpose: implements the CLI interpreter object and shared console-style interpreter behavior for CLI/TUI notification handling.
- Important symbols/config: `cli_interp_base`, concrete `cli_interp`, global `cli_suppress_notification`, `should_print_stop_to_console`, observer callbacks like `on_normal_stop`, `on_user_selected_context_changed`, and interpreter factory registration via `interp_factory_register`.
- Dependencies: interpreter framework (`interp`), CLI output (`cli_ui_out`), command execution, readline setup/teardown, inferior/thread stop state, thread FSM ownership, and event/observable hooks.
- Integration role: connects the generic interpreter framework to CLI-specific input handling and output rendering; it decides when stop/context events should be mirrored to console-style frontends.
- Risks: stop-printing policy is intentionally heuristic and tied to thread FSM ownership, so behavior around async stepping/breakpoints is subtle; `exec` temporarily swaps `current_uiout` and stream targets, making nesting and exception safety important.
- Study notes: `cli_interp_base` is the reusable notification policy layer, while `cli_interp` is the actual interactive console instance that wires readline and command execution to a `cli_ui_out`.
