# Research: sources/bpf-next/net/can/j1939/Kconfig

Source group: `group-004042-c7f63514cc86`
Grouped report: `Docs/researches/groups/group-004042-c7f63514cc86_research.md`

## `sources/bpf-next/net/can/j1939/Kconfig`
- Purpose: Kconfig entry for SAE J1939 support.
- Important config: `CONFIG_CAN_J1939` is a tristate depending on `CAN`.
- Integration role: enables building the in-kernel J1939 socket type and related transport/network-management logic.
- Study notes: help text explicitly scopes implementation to J1939-21 and J1939-81.
