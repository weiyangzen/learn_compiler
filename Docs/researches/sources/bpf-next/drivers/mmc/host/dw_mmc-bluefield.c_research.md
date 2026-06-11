# Research: sources/bpf-next/drivers/mmc/host/dw_mmc-bluefield.c

Source group: `group-002317-c76e4ace749c`
Grouped report: `Docs/researches/groups/group-002317-c76e4ace749c_research.md`

## `sources/bpf-next/drivers/mmc/host/dw_mmc-bluefield.c`
- Purpose: BlueField-specific extension layer for the Synopsys DW MSHC core.
- Important symbols/config: `dw_mci_bluefield_set_ios()` programs `UHS_REG_EXT` sample/drive fields to fixed values; `dw_mci_bluefield_hw_reset()` uses ARM SMC call `BLUEFIELD_SMC_SET_EMMC_RST_N`; `bluefield_drv_data` plugs these hooks into core DW MMC.
- Dependencies: generic `dw_mmc` and `dw_mmc-pltfm` layers, ARM SMCCC firmware interface, OF match table.
- Integration role: thin SoC adapter registered via `dw_mci_pltfm_register()`, relying on generic DW core for all request/DMA/state-machine behavior.
- Risks: hard-coded sample/drive settings may be board/stepping sensitive; reset depends on secure firmware behavior and only logs `res.a0` failure.
- Study notes: this file is almost entirely policy hooks; real behavior lives in `dw_mmc.c`.
