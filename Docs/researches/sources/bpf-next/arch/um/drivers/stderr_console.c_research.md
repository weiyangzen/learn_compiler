# Research: sources/bpf-next/arch/um/drivers/stderr_console.c

Source group: `group-000897-8b057a32112a`
Grouped report: `Docs/researches/groups/group-000897-8b057a32112a_research.md`

## `sources/bpf-next/arch/um/drivers/stderr_console.c`
Purpose: minimal console that writes kernel output straight to host stderr.

Important symbols/configuration: `use_stderr_console` is controlled by `stderr=` boot arg; `stderr_console_write()` writes to fd 2 through `generic_write`; it registers very early with `console_initcall`, then deliberately unregisters later with `__initcall(unregister_stderr)`.

Dependencies/integration: independent fallback console.

Risks/study notes: the explicit late unregister exists because staying registered breaks `/dev/console` opening later. This console is for early visibility, not a persistent runtime console.
