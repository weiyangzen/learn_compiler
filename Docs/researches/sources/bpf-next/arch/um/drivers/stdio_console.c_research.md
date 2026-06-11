# Research: sources/bpf-next/arch/um/drivers/stdio_console.c

Source group: `group-000897-8b057a32112a`
Grouped report: `Docs/researches/groups/group-000897-8b057a32112a_research.md`

## `sources/bpf-next/arch/um/drivers/stdio_console.c`
Purpose: UML virtual console driver for `tty*` consoles, using the generic line/channel infrastructure.

Important symbols/configuration: `MAX_TTYS = 16`; `opts` sets console announce/title/raw defaults; `driver` registers mconsole device name `con`; `stdio_init()` registers all lines, resolves default configs from `vt_conf`, `def_conf`, `CONFIG_CON_CHAN`, and `CONFIG_CON_ZERO_CHAN`, then registers the console.

Dependencies/integration: mirrors `ssl.c` but for system consoles rather than serial lines. Boot option `con...` is parsed by `console_chan_setup()` with a special case to ignore `console=`.

Risks/study notes: the `"sole="` check is intentionally a suffix test for `console=` because `__setup("con", ...)` matches both. Default console 0 and other consoles can differ because of separate Kconfig defaults.
