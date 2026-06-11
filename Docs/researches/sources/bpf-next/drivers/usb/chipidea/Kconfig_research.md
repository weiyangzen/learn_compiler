# Research: sources/bpf-next/drivers/usb/chipidea/Kconfig

Source group: `group-003400-8f4f75bacc63`
Grouped report: `Docs/researches/groups/group-003400-8f4f75bacc63_research.md`

## `sources/bpf-next/drivers/usb/chipidea/Kconfig`
- Purpose: build-time configuration surface for the ChipIdea HDRC core and its glue drivers.
- Important symbols: `USB_CHIPIDEA`, role suboptions `USB_CHIPIDEA_UDC` and `USB_CHIPIDEA_HOST`, and glue-driver configs for PCI, MSM, NPCM, i.MX, generic USB2, and Tegra.
- Dependencies/integration: top-level symbol depends on mixed host/gadget/HAS_DMA conditions and selects `EXTCON`, `RESET_CONTROLLER`, `USB_ULPI_BUS`, and `USB_ROLE_SWITCH`.
- Risks/study notes: host and gadget can be enabled independently, so runtime code must tolerate single-role builds. Glue drivers mostly default to `USB_CHIPIDEA`, which broadens build coverage.
