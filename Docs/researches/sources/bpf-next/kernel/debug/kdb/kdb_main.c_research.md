# Research: sources/bpf-next/kernel/debug/kdb/kdb_main.c

Source group: `group-003911-ee23bebce6b8`
Grouped report: `Docs/researches/groups/group-003911-ee23bebce6b8_research.md`

## `sources/bpf-next/kernel/debug/kdb/kdb_main.c`
- Purpose: main KDB command processor and session loop. It owns command registration, environment variables, command parsing, session prompts/history, CPU/task switching, and most built-in debugger commands.
- Important symbols/configuration: `kdb_cmd_enabled` is a module parameter filtered by `kdb_check_for_lockdown()`; `__env[]` seeds runtime vars like `PROMPT`, `MOREPROMPT`, `RADIX`, `MDCOUNT`, `DTABCOUNT`, `BYTESPERWORD`; `kdb_parse()` tokenizes and dispatches commands; `kdb_local()` runs the REPL; `kdb_main_loop()` arbitrates multi-CPU debugger control.
- Dependencies/integration: uses `kgdb_info`, task/process iteration, kallsyms lookups, security lockdown APIs, sysrq, kmsg dump, proc/task metadata, and exports registration helpers `kdb_register()` / `kdb_unregister()` for other modules.
- Risks/study notes: command parsing is in-place and buffer-limited (`CMD_BUFLEN`, `MAXARGC`); many static globals make behavior session-stateful; built-ins like `md/mm/go/rm/cpu/pid/kill/per_cpu` are useful entry points for understanding permission flags (`KDB_ENABLE_*`) and how read/write/flow-control operations are gated.
