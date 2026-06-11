# Research: sources/bpf-next/net/can/Kconfig

Source group: `group-004041-8e26d7953114`
Grouped report: `Docs/researches/groups/group-004041-8e26d7953114_research.md`

## `sources/bpf-next/net/can/Kconfig`
Purpose: build-time configuration for the CAN core and major PF_CAN protocol modules.

Important symbols/configuration: `CAN` selects `SKB_EXTENSIONS`; protocol toggles include `CAN_RAW`, `CAN_BCM`, `CAN_GW`, `CAN_ISOTP`, plus nested `net/can/j1939/Kconfig`; `CAN_RAW`, `CAN_BCM`, and `CAN_GW` default to `y`.

Dependencies and integration: controls whether the core in `net/can/Makefile` and protocol modules are compiled; help text documents user-facing socket families/protocols and positions `CAN_GW` as netlink-configured routing/modification support.

Risks: default-enabled protocol modules affect ABI surface and potentially module footprint when `CAN=y/m`; otherwise this is straightforward configuration metadata.

Study notes: this file is the feature menu for PF_CAN, not controller drivers; driver selection lives elsewhere under network device support.
