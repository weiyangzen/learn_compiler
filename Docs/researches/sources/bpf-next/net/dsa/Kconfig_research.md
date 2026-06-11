# Research: sources/bpf-next/net/dsa/Kconfig

Source group: `group-004056-bdf442530cd7`
Grouped report: `Docs/researches/groups/group-004056-bdf442530cd7_research.md`

## `sources/bpf-next/net/dsa/Kconfig`
- Purpose: build-time configuration for the DSA core and its tagging protocol drivers.
- Important symbols/config: `NET_DSA` menuconfig plus many `NET_DSA_TAG_*` tristates; core selects `GRO_CELLS`, `NET_SWITCHDEV`, `PHYLINK`, `NET_DEVLINK`.
- Dependencies/integration: DSA core requires `INET` and `NETDEVICES`, with bridge/HSR compatibility constraints; tag drivers are selected independently by switch drivers.
- Configuration role: enumerates supported tag formats and some shared helper configs like `NET_DSA_TAG_BRCM_COMMON` and `NET_DSA_TAG_DSA_COMMON`.
- Risks/study notes: runtime capabilities depend heavily on which taggers are enabled; some source-level compatibility paths are guarded with `IS_ENABLED()` checks against these symbols.
