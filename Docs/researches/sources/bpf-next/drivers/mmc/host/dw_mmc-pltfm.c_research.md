# Research: sources/bpf-next/drivers/mmc/host/dw_mmc-pltfm.c

Source group: `group-002317-c76e4ace749c`
Grouped report: `Docs/researches/groups/group-002317-c76e4ace749c_research.md`

## `sources/bpf-next/drivers/mmc/host/dw_mmc-pltfm.c`
- Purpose: common platform-device wrapper for DW MSHC, plus a small SoCFPGA-specific init helper.
- Important symbols/config: `dw_mci_pltfm_register()` allocates the host, gets IRQ and MMIO resource, sets `phy_regs`, stores `drv_data`, then calls `dw_mci_probe()`. `dw_mci_socfpga_priv_init()` writes sysmgr clock-phase settings when `clk-phase-sd-hs` is present.
- Dependencies: platform bus APIs, generic DW core, optional Altera sysmgr regmap, OF match table.
- Integration role: almost every SoC-specific DW driver in this group delegates probing/removal through this file.
- Risks: very thin wrapper, so most failure handling is pushed down to `dw_mci_probe()`. SoCFPGA phase programming quietly degrades if sysmgr lookup fails.
- Study notes: this file defines the standard extension pattern: SoC driver prepares `struct dw_mci_drv_data`, then calls `dw_mci_pltfm_register()`.
