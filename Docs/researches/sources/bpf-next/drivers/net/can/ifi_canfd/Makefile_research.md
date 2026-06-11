# Research: sources/bpf-next/drivers/net/can/ifi_canfd/Makefile

Source group: `group-002356-ec1278cee5dc`
Grouped report: `Docs/researches/groups/group-002356-ec1278cee5dc_research.md`

## `sources/bpf-next/drivers/net/can/ifi_canfd/Makefile`
- Purpose: build rule for the IFI CANFD driver.
- Important symbols/configuration: `obj-$(CONFIG_CAN_IFI_CANFD) += ifi_canfd.o`.
- Dependencies: tied directly to the Kconfig symbol above.
- Integration role: single-object module; all runtime logic is concentrated in `ifi_canfd.c`.
- Risks: none visible.
- Study notes: confirms there are no split compilation units for this driver in the provided subset.
