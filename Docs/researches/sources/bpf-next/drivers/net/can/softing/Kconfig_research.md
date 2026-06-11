# Research: sources/bpf-next/drivers/net/can/softing/Kconfig

Source group: `group-002359-c46c016093a9`
Grouped report: `Docs/researches/groups/group-002359-c46c016093a9_research.md`

## `sources/bpf-next/drivers/net/can/softing/Kconfig`
- Kconfig for Softing CAN support: generic `CAN_SOFTING` core plus optional `CAN_SOFTING_CS` PCMCIA frontend, with explicit firmware dependency note and warning that dual-bus cards are controlled at card scope rather than independently.
- Risks/study notes: the warning is architecturally significant and matches the implementation’s shared start/stop/bus-off handling across both buses.
