# Research: sources/bpf-next/drivers/net/can/cc770/Kconfig

Source group: `group-002354-129974be30df`
Grouped report: `Docs/researches/groups/group-002354-129974be30df_research.md`

## `sources/bpf-next/drivers/net/can/cc770/Kconfig`
- Purpose: Kconfig menu for Bosch CC770 / Intel AN82527 CAN controller support.
- Important symbols/configuration: `CAN_CC770` enables the family; `CAN_CC770_ISA` selects the legacy ISA frontend; `CAN_CC770_PLATFORM` selects a generic platform-bus frontend.
- Dependencies: family depends on `HAS_IOMEM`; ISA frontend additionally requires `HAS_IOPORT`.
- Integration role: defines the selectable frontends for the CC770 family in the CAN subtree.
- Risks: none in code here; it is purely configuration metadata.
- Study notes: this file indicates the CC770 family has both legacy ISA and platform wrappers, similar to how C_CAN splits transport from core logic.
