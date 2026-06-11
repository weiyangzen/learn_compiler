# Research: sources/binutils-gdb/gprofng/src/Command.h

Source group: `group-000464-3365febaddf6`
Grouped report: `Docs/researches/groups/group-000464-3365febaddf6_research.md`

## `sources/binutils-gdb/gprofng/src/Command.h`
- Purpose: defines the command vocabulary, parser-facing metadata, and small UI tab metadata.
- Important symbols: `enum CmdType` is the full token space, including real commands, help sentinels, internal-only tokens, and parser error returns; `Cmdtable` describes a command string/alias/help line; `Command` exposes the static parser/help API; `DispTab` stores GUI tab visibility/order/availability.
- Dependencies: pulls in metrics/history/types/vector/enums headers because command handling spans many report types.
- Integration role: shared contract between parser, help system, and any code dispatching on command tokens.
- Risks: enum ordering is partly protocol, not just style; comments explicitly require matching `Command.cc`, so edits here have cross-file behavior impact.
- Study notes: `DEFAULT_METRICS`, `DEFAULT_SORT`, and token strings like `ALL_CMD`/`ANY_CMD` are configuration defaults consumed elsewhere.
