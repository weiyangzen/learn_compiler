# Research: sources/bpf-next/drivers/net/can/c_can/Kconfig

Source group: `group-002354-129974be30df`
Grouped report: `Docs/researches/groups/group-002354-129974be30df_research.md`

## `sources/bpf-next/drivers/net/can/c_can/Kconfig`
- Purpose: Kconfig menu for Bosch C_CAN/D_CAN support and its bus-specific frontends.
- Important symbols/configuration: `CAN_C_CAN` enables the shared core; `CAN_C_CAN_PLATFORM` and `CAN_C_CAN_PCI` select platform-bus and PCI wrappers respectively.
- Dependencies: base menu depends on `HAS_IOMEM`; PCI frontend additionally depends on `PCI`.
- Integration role: controls whether the shared multi-object driver (`c_can.o`) and bus adapters are built.
- Risks: enabling only the core without a transport frontend is not useful by itself in this subtree.
- Study notes: extremely small; the real implementation split is core logic in `c_can_main.c` plus per-bus register-access/probe code.
