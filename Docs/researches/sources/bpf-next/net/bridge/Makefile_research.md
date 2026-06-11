# Research: sources/bpf-next/net/bridge/Makefile

Source group: `group-004037-9cd33206c466`
Grouped report: `Docs/researches/groups/group-004037-9cd33206c466_research.md`

## `sources/bpf-next/net/bridge/Makefile`
- Purpose: object composition for the bridge subsystem.
- Important configuration: `bridge.o` aggregates core files, with conditional additions for sysfs, netfilter, snooping, VLAN filtering, switchdev, MRP, and CFM. `br_netfilter.o` is split into core plus IPv6-specific object.
- Integration role: maps Kconfig booleans to concrete object inclusion and builds nested `netfilter/` subdir under `CONFIG_NETFILTER`.
- Study notes: `bridge-$(CONFIG_BRIDGE_CFM) += br_cfm.o br_cfm_netlink.o` is the direct linkage path for the CFM implementation described below.
