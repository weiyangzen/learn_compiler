# Research: sources/bpf-next/net/switchdev/Kconfig

Source group: `group-004148-9dff20af0bc8`
Grouped report: `Docs/researches/groups/group-004148-9dff20af0bc8_research.md`

## `sources/bpf-next/net/switchdev/Kconfig`
- Purpose: defines `CONFIG_NET_SWITCHDEV`, the core build switch for switchdev support.
- Configuration: boolean option depends on `INET`; help text frames switchdev broadly as hardware offload glue for L2/L3 switching and flow-offload devices, including embedded/SR-IOV switch functions.
- Integration role: gates compilation of the switchdev core API used by drivers and bridge/LAG offload paths.
- Risks/study notes: despite being “switch” themed, the help text makes scope wider than Ethernet switching only; consumers should not assume purely L2 semantics.
