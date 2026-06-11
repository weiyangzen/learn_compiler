# Research: sources/bpf-next/drivers/net/can/ifi_canfd/Kconfig

Source group: `group-002356-ec1278cee5dc`
Grouped report: `Docs/researches/groups/group-002356-ec1278cee5dc_research.md`

## `sources/bpf-next/drivers/net/can/ifi_canfd/Kconfig`
- Purpose: Kconfig entry that enables the IFI CAN_FD platform driver as `CONFIG_CAN_IFI_CANFD`.
- Important symbols/configuration: `depends on HAS_IOMEM`; `tristate` build option; help text describes an FPGA/CPLD soft IP attached through the platform bus.
- Dependencies: build-time only; no runtime logic here.
- Integration role: gates compilation of `ifi_canfd.o` from the local Makefile.
- Risks: none in code, but it exposes no additional dependency checks beyond MMIO presence.
- Study notes: useful only as the top-level enablement point for the IFI driver.
