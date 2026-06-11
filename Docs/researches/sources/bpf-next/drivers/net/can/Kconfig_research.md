# Research: sources/bpf-next/drivers/net/can/Kconfig

Source group: `group-002354-129974be30df`
Grouped report: `Docs/researches/groups/group-002354-129974be30df_research.md`

## `sources/bpf-next/drivers/net/can/Kconfig`
- Purpose: top-level Kconfig menu for CAN network device drivers and common CAN netlink support.
- Important symbols/configuration: `CAN_DEV` gates the subtree; `CAN_NETLINK` enables the shared CAN device framework; `CAN_CALC_BITTIMING` toggles bitrate-to-timing calculation; individual drivers (`CAN_AT91`, `CAN_BXCAN`, `CAN_CAN327`, etc.) add hardware/virtual implementations.
- Dependencies: many entries depend on bus/platform capabilities (`HAS_IOMEM`, `PCI`, `TTY`, `OF`, `COMPILE_TEST`) and some select shared facilities like `CAN_RX_OFFLOAD` or `NET_DEVLINK`.
- Integration role: determines which driver objects are reachable from the build and whether shared framework features are compiled into `can-dev`.
- Risks: `CAN_NETLINK` is effectively required for most real hardware drivers; disabling `CAN_CALC_BITTIMING` pushes more responsibility to userspace to supply raw timing fields.
- Study notes: the `source` includes show the CAN subtree structure. This file is the quickest overview of which drivers live under `drivers/net/can/`.
