# Research: sources/bpf-next/include/linux/platform_data/txx9/ndfmc.h

Source group: `group-003801-0ac0f18c240f`
Grouped report: `Docs/researches/groups/group-003801-0ac0f18c240f_research.md`

## `sources/bpf-next/include/linux/platform_data/txx9/ndfmc.h`
Purpose: Toshiba TXx9 NAND flash controller platform data. Key symbols: `NDFMC_PLAT_FLAG_*`, `struct txx9ndfmc_platform_data`, and `txxx9_ndfmc_init()`. Integration role is passing timing, channel masks, and width/write-protect configuration into controller init. Risks/study: multiple bitmasks (`ch_mask`, `wp_mask`, `wide_mask`) must align with per-channel hardware.
