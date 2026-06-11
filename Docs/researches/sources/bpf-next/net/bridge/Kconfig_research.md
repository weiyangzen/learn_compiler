# Research: sources/bpf-next/net/bridge/Kconfig

Source group: `group-004037-9cd33206c466`
Grouped report: `Docs/researches/groups/group-004037-9cd33206c466_research.md`

## `sources/bpf-next/net/bridge/Kconfig`
- Purpose: Kconfig surface for the bridge subsystem and optional bridge features.
- Important configuration: `BRIDGE` selects `LLC` and `STP`. Optional booleans gate IGMP/MLD snooping, VLAN filtering, MRP, and CFM.
- Defaults: snooping defaults `y`; VLAN filtering, MRP, and CFM default `n`.
- Integration role: controls which bridge source files are compiled and which runtime features exist.
- Study notes: help text clarifies user-visible behavior and module names; `BRIDGE_CFM` is the feature gate for the CFM source files in this manifest.
