# Research: sources/bpf-next/net/appletalk/Kconfig

Source group: `group-004025-3a2e0dc39bef`
Grouped report: `Docs/researches/groups/group-004025-3a2e0dc39bef_research.md`

## `sources/bpf-next/net/appletalk/Kconfig`
Purpose: configuration entry for AppleTalk protocol support.

Important symbols/configuration:
- `config ATALK` is a tristate.
- Selects `LLC`, reflecting AppleTalk’s dependence on LLC/SNAP framing in this implementation.

Dependencies/integration:
- Included from `net/Kconfig`; enables `net/appletalk/Makefile`.
- User-space note points to `netatalk`, but no code dependency is implied here.

Risks:
- None in code; key detail is that enabling AppleTalk also enables LLC.

Study notes:
- Minimal Kconfig; real behavior lives in `ddp.c`, `aarp.c`, proc/sysctl files.
