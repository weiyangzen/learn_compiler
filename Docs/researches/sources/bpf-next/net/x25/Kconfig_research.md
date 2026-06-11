# Research: sources/bpf-next/net/x25/Kconfig

Source group: `group-004158-dbcbe5b0c60f`
Grouped report: `Docs/researches/groups/group-004158-dbcbe5b0c60f_research.md`

## `sources/bpf-next/net/x25/Kconfig`
- Purpose: Kconfig entry for the X.25 packet layer.
- Important symbols/config: `CONFIG_X25` is tristate and documents dependency on LAPB and optional async/LAPB-over-Ethernet usage.
- Dependencies/integration: controls whether `net/x25` builds at all.
- Risks/study notes: help text makes clear this is old WAN protocol support with multiple external prerequisites not defined in this file.
