# Research: sources/bpf-next/drivers/mmc/core/quirks.h

Source group: `group-002314-d81c95cdf183`
Grouped report: `Docs/researches/groups/group-002314-d81c95cdf183_research.md`

## `sources/bpf-next/drivers/mmc/core/quirks.h`
- Purpose: static quirk/fixup tables and matcher logic for known SD/MMC/SDIO device bugs and vendor-specific behavior.
- Important symbols/configuration: tables `mmc_sd_fixups`, `mmc_blk_fixups`, `mmc_ext_csd_fixups`, `sdio_fixup_methods`, `sdio_card_init_methods`; examples include broken cache flush/poweroff notify, broken trim/secure erase, no CMD23, long read timeout, broken HPI, broken MDT; `mmc_fixup_device()` matches on manfid/oemid/name/CIS/ext_csd rev/revision range/OF compatible/date and calls the table’s fixup function.
- Dependencies: fixup macros and helpers from `card.h`, OF compatibility matching, CID/EXT_CSD fields populated during card decode.
- Integration role: policy override layer that patches capability/quirk bits after identification and before normal operation relies on them.
- Risks: matching is order-sensitive and depends on accurate decoded CID dates/revisions; overly broad entries can disable features on unaffected devices; quirks materially change erase, trim, tuning, cache, and poweroff behavior.
- Study notes: `mmc.c` explicitly runs `mmc_fixup_device(card, mmc_ext_csd_fixups)` after EXT_CSD revision is known; read the matcher at the bottom after skimming the tables.
