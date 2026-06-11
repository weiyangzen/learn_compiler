# Research: sources/bpf-next/drivers/net/wireless/marvell/mwifiex/pcie_quirks.c

Source group: `group-002829-371b2817acf4`
Grouped report: `Docs/researches/groups/group-002829-371b2817acf4_research.md`

## `sources/bpf-next/drivers/net/wireless/marvell/mwifiex/pcie_quirks.c`
- Purpose: platform-specific PCIe reset quirks, currently focused on Microsoft Surface systems where normal FLR is insufficient for firmware recovery.
- Important symbols/configuration: `mwifiex_quirk_table` matches DMI vendor/product/SKU entries and sets `QUIRK_FW_RST_D3COLD`; `mwifiex_initialize_quirks()` records matched flags in `pcie_service_card->quirks`.
- Reset behavior: `mwifiex_pcie_reset_d3cold_quirk()` power-cycles both the Wi-Fi function and its upstream bridge by forcing D3cold then restoring D0, working around parent/child power-state mismatches seen on some systems.
- Dependencies: Linux DMI APIs and PCI power-management/state-save helpers; relies on `pcie_service_card` from `pcie.h`.
- Integration role: called from PCIe probe to set quirk flags and from `mwifiex_pcie_reset_prepare()` in `pcie.c` to replace ineffective FLR with a platform-specific recovery path.
- Risks: DMI matching is static and platform-specific; the bridge power-cycle path is invasive and assumes the upstream bridge is safe to toggle in tandem with the device.
- Study notes: this file is small but important for understanding why reset handling in `pcie.c` branches on `QUIRK_FW_RST_D3COLD`.
