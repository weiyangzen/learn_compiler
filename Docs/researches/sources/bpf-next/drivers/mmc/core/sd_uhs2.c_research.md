# Research: sources/bpf-next/drivers/mmc/core/sd_uhs2.c

Source group: `group-002315-4bff6d8f1173`
Grouped report: `Docs/researches/groups/group-002315-4bff6d8f1173_research.md`

## `sources/bpf-next/drivers/mmc/core/sd_uhs2.c`
Purpose: UHS-II specific attach/reinit/suspend logic and SD-TRAN packet preparation for hosts/cards supporting the separate UHS-II transport. Important symbols: `sd_uhs2_power_up/off()`, `sd_uhs2_dev_init()`, `sd_uhs2_enum()`, `sd_uhs2_config_read/write()`, `sd_uhs2_go_dormant_state()`, `sd_uhs2_init_card()`, `sd_uhs2_legacy_init()`, `mmc_attach_sd_uhs2()`, `mmc_uhs2_prepare_cmd()`, and `sd_uhs2_ops`. Dependencies: `host->ops->uhs2_control`, `init_sd_express`-adjacent timing constants, legacy SD helpers from `sd.c`/`sd_ops.c`, runtime PM, and UHS-II register/layout macros from `<linux/mmc/sd_uhs2.h>`. Integration role: parallel attach path to classic SD, then reuses legacy SD commands over SD-TRAN once UHS-II config is complete. Risks: many config fields are interpreted from raw response words with minimal validation; only point-to-point topology is supported; comments note current support is mostly 2-lane full duplex/high-duplex modes. Study notes: separate the phases mentally: PHY init, broadcast `DEVICE_INIT`, `ENUMERATE`, CFG reads/writes, optional dormant-state speed transition, then legacy SD init for CID/CSD/SCR/high-power CMD6.
