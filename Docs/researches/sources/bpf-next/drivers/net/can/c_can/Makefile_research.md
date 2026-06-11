# Research: sources/bpf-next/drivers/net/can/c_can/Makefile

Source group: `group-002354-129974be30df`
Grouped report: `Docs/researches/groups/group-002354-129974be30df_research.md`

## `sources/bpf-next/drivers/net/can/c_can/Makefile`
- Purpose: build manifest for the Bosch C_CAN driver family.
- Important symbols/configuration: `c_can-objs += c_can_ethtool.o c_can_main.o` defines the shared core object; platform and PCI wrappers are separate objects behind `CONFIG_CAN_C_CAN_PLATFORM` and `CONFIG_CAN_C_CAN_PCI`.
- Dependencies: mirrors the Kconfig split between shared logic and bus-specific shims.
- Integration role: shows that `c_can.o` is a multi-object composite, not a single source file.
- Risks: none in logic, but this file matters when tracing symbol origins during linking.
- Study notes: use this to understand why exported helpers from `c_can_main.c` are consumed by both platform and PCI drivers.
