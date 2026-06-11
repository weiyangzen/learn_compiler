# Research: sources/bpf-next/drivers/mmc/host/sdhci-pci-gli.c

Source group: `group-002324-d38125077c6b`
Grouped report: `Docs/researches/groups/group-002324-d38125077c6b_research.md`

## `sources/bpf-next/drivers/mmc/host/sdhci-pci-gli.c`
- Purpose: large vendor driver for several Genesys Logic PCIe SDHCI variants: `GL9750`, `GL9755`, `GL9763E`, and `GL9767`, including SD/UHS, UHS2, CQE, HS400 ES, SD Express, PLL/SSC tuning, MSI, and PM quirks.
- Important symbols/configuration: `gl9750_*` and `gl9755_*` handle write-test gate enable/disable, PLL/SSC programming, and tuning fallback; `gl9767_*` adds VHS access mode switching, UHS2 PHY reset, SD Express init, debounce/card-event handling, and low-power negotiation; `gl9763e_*` adds eMMC-only caps, CQHCI ops, HS400 enhanced strobe, and runtime/system PM; file-local `sdhci_ops`/`sdhci_pci_fixes` instances define per-chip behavior.
- Dependencies/integration: uses `FIELD_PREP/GET`, PCI config space APIs, SDHCI core, `sdhci-cqhci.h`, `cqhci.h`, and `sdhci-uhs2.h`; integrates through `probe_slot`, optional `add_host/remove_host`, PM callbacks, and chip-specific `sdhci_pci_fixes` exports.
- Risks: extensive magic register programming with many undocumented timing values; multiple state machines are coupled (`WT` gate, `VHS` read/write mode, internal clock stability, UHS2 reset, CQE enablement), so ordering bugs are plausible; several paths intentionally stretch timing beyond spec due to silicon behavior.
- Study notes: trace by chip family, not by function name; compare `set_clock`, `reset`, `set_power`, and `probe_slot` for each device, then follow the matching `sdhci_*_ops` table to see what the core will actually call.
