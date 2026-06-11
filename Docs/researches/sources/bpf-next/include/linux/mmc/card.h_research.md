# Research: sources/bpf-next/include/linux/mmc/card.h

Source group: `group-003787-b120cf0863d3`
Grouped report: `Docs/researches/groups/group-003787-b120cf0863d3_research.md`

## `sources/bpf-next/include/linux/mmc/card.h`
- Purpose: card-side data structures for MMC/SD/SDIO devices, parsed register state, quirks, and physical partition metadata.
- Important symbols/config:
  - Register-decoded structs: `mmc_cid`, `mmc_csd`, `mmc_ext_csd`, `sd_scr`, `sd_ssr`, `sd_switch_caps`, `sd_ext_reg`, `sd_uhs2_config`, `sdio_cccr`, `sdio_cis`.
  - `struct mmc_part` describes eMMC boot/GP/RPMB physical partitions and area types.
  - `struct mmc_card` is the central device object: host/device linkage, OCR/RCA/type/state/quirks, parsed raw CID/CSD/SCR/SSR data, SDIO function array, speed/drive data, debugfs, partition table, and per-card workqueue.
  - Inline helpers/macros: `mmc_large_sector()`, `mmc_card_enable_async_irq()`, `mmc_card_is_blockaddr()`, `mmc_card_{mmc,sd,sdio,sd_combo}`.
- Dependencies/integration:
  - Depends on driver core (`struct device`), mod_devicetable IDs, and is consumed by MMC core, block layer, SDIO function drivers, and host drivers.
  - `struct mmc_card` bridges host capabilities with parsed card capabilities from protocol responses.
- Risks:
  - `mmc_ext_csd` packs many raw and decoded fields; callers must know whether they want normalized values or raw register bytes.
  - Quirk bits materially alter protocol behavior; missing or wrong quirk assignment can cause corruption or device lockups.
  - Physical partition info is user-visible/storage-critical.
- Study notes:
  - Use this file as the semantic model for on-card capabilities after the protocol-level constants from `mmc.h`, `sd.h`, and `sdio.h` are decoded.
