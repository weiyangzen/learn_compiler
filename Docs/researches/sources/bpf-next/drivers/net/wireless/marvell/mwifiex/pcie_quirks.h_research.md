# Research: sources/bpf-next/drivers/net/wireless/marvell/mwifiex/pcie_quirks.h

Source group: `group-002829-371b2817acf4`
Grouped report: `Docs/researches/groups/group-002829-371b2817acf4_research.md`

## `sources/bpf-next/drivers/net/wireless/marvell/mwifiex/pcie_quirks.h`
- Purpose: quirk interface header for PCIe-specific platform workarounds.
- Important symbols/configuration: defines `QUIRK_FW_RST_D3COLD` as the current quirk bit; declares `mwifiex_initialize_quirks()` and `mwifiex_pcie_reset_d3cold_quirk()`.
- Integration role: included by `pcie.c` to keep quirk detection and quirked reset behavior separated from the main transport logic.
- Dependencies: inherits PCIe transport types through `pcie.h`.
- Risks: quirk flags are plain bitfields with no namespacing beyond this header, so future additions should stay consistent with `pcie_service_card->quirks` usage.
- Study notes: minimal header; most meaning comes from the implementation in `pcie_quirks.c` and the call sites in `pcie.c`.
