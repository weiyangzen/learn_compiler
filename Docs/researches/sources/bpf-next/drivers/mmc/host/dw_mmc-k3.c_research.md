# Research: sources/bpf-next/drivers/mmc/host/dw_mmc-k3.c

Source group: `group-002317-c76e4ace749c`
Grouped report: `Docs/researches/groups/group-002317-c76e4ace749c_research.md`

## `sources/bpf-next/drivers/mmc/host/dw_mmc-k3.c`
- Purpose: Hisilicon K3-family DW MSHC extensions for Hi4511/Hi6220/Hi3660, mainly clocking, voltage switching, and tuning policy.
- Important symbols/config: `struct k3_priv`, timing table `hs_timing_cfg`, voltage syscon bits `AO_SCTRL_SEL18`/`SDCARD_IO_SEL18`, `dw_mci_hi6220_switch_voltage()`, `dw_mci_hi3660_execute_tuning()`, `dw_mci_hs_set_timing()`, and distinct `drv_data` instances for K3/Hi6220/Hi3660.
- Dependencies: DW core hooks, regmap/syscon, regulator framework, MMC timing enums, clock framework.
- Integration role: multi-SoC adapter layer; common probe matches compat string to the right `drv_data` and delegates to generic `dw_mci_pltfm_register()`.
- Risks: timing setup is table-driven off `host->mmc->index`, so controller numbering matters. `dw_mci_hi6220_execute_tuning()` is a stub returning success, implying no real tuning. Voltage switching depends on optional syscon presence and sometimes skips SDIO controller `DWMMC_SDIO_ID`.
- Study notes: Hi3660 is the most complex subtarget here; it adds custom timing search over 32 phases and programs UHS/GPIO timing registers directly.
