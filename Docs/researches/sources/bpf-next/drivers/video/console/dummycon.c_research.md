# Research: sources/bpf-next/drivers/video/console/dummycon.c

Source group: `group-003476-9a2bde1f6ae6`
Grouped report: `Docs/researches/groups/group-003476-9a2bde1f6ae6_research.md`

## `sources/bpf-next/drivers/video/console/dummycon.c`
Purpose: minimal fallback `consw` implementation used when no real low-level console is active, and as the starting console before fbcon takeover. Most operations are intentionally no-ops.

Important symbols/config: `DUMMY_COLUMNS`, `DUMMY_ROWS`, `dummy_con`, and the deferred-takeover notifier machinery behind `CONFIG_FRAMEBUFFER_CONSOLE_DEFERRED_TAKEOVER`. `dummycon_putc()` / `putcs()` notify registered listeners when the first non-erase output occurs.

Dependencies/integration role: depends on console/vt core and optionally on the deferred fbcon takeover path. It exports `dummy_con` so generic console code can fall back to it.

Risks/study notes: this driver does not render anything; it just tracks geometry and, optionally, output activity. Deferred takeover correctness depends on `console_lock` discipline, and erase-only writes are intentionally ignored to avoid spurious handoff.
