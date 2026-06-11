# Research: sources/binutils-gdb/gdb/record.c

Source group: `group-000346-1ca21ca3c47e`
Grouped report: `Docs/researches/groups/group-000346-1ca21ca3c47e_research.md`

## `sources/binutils-gdb/gdb/record.c`
- Purpose: common record/replay control layer shared across recording backends. It owns CLI commands, shared helpers, stop/unpush lifecycle, and history-print command parsing.
- Important symbols/configuration:
  - `record_debug`: global debug switch used across record code.
  - Command list roots: `record_cmdlist`, `set_record_cmdlist`, `show_record_cmdlist`, `info_record_cmdlist`.
  - `find_record_target`, `require_record_target`, `record_preopen`, `record_start`, `record_stop` implement backend-neutral start/stop dispatch.
  - `record_check_stopped_by_breakpoint` converts breakpoint tables into `target_stop_reason`.
- CLI integration:
  - Adds `record`, `record save`, `record delete`, `record stop`, `record goto {begin,end,N}`, `record instruction-history`, and `record function-call-history`.
  - History commands parse modifiers (`/m`, `/s`, `/r`, `/b`, `/f`, `/p`, `/a` for instruction history; `/l`, `/i`, `/c`, `/a` for call history) and ranges/context.
  - `instruction-history-size` and `function-call-history-size` are validated to stay within `INT_MAX` despite unsigned command storage.
- Dependencies:
  - Uses generic `target_*record*` hooks exposed by record-capable targets, CLI infrastructure, breakpoint queries, disassembly flags, interpreter notifications, and inferior selection change notifications.
- Integration role: this file is the user-visible façade; concrete backends like `record-full` plug into its command lists and generic target hooks.
- Risks:
  - The parsing code is hand-written and stateful; modifier/range edge cases live here.
  - Command dispatch relies on exact strings executed via `execute_command_to_string`, so alias/command-name changes can ripple.
- Study notes:
  - For backend behavior, follow `target_*` virtual calls from these command handlers into `record-full.c` or `record-btrace` elsewhere.
  - `record_delete` is a semantic boundary: it truncates future replay history and returns the user to recording from the current state.
