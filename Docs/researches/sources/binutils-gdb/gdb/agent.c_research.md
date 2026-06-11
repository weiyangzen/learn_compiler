# Research: sources/binutils-gdb/gdb/agent.c

Source group: `group-000276-6db9cd109c61`
Grouped report: `Docs/researches/groups/group-000276-6db9cd109c61_research.md`

## `sources/binutils-gdb/gdb/agent.c`
Purpose: small control module for enabling/disabling GDB’s use of an in-inferior “agent” helper, if supported by the target.

Important symbols/configuration:
- User setting: `set/show agent`, backed by `can_use_agent` enum values `"on"`/`"off"`.
- `set_can_use_agent` toggles target state and ensures required symbols are looked up before enabling.
- `agent_new_objfile` opportunistically looks up agent symbols when new objfiles arrive.

Dependencies/integration:
- Talks to `gdbsupport/agent.h` via `agent_loaded_p`, `agent_look_up_symbols`, `target_use_agent`.
- Hooks the `new_objfile` observer and registers a standard set/show command.

Risks:
- Behavior is entirely target- and symbol-dependent; enabling can silently fall back to off if `target_use_agent` fails.
- Symbol lookup is deferred until needed, so debugging symbol availability directly affects feature activation timing.

Study notes:
- This file is policy/UI glue, not the agent implementation.
- The main thing to trace next is the target-layer contract in `gdbsupport/agent.h` and the target’s `target_use_agent` implementation.
