# Research: sources/bpf-next/drivers/md/Kconfig

Source group: `group-002073-7dadae4a5a4d`
Grouped report: `Docs/researches/groups/group-002073-7dadae4a5a4d_research.md`

## `sources/bpf-next/drivers/md/Kconfig`
- Top-level configuration for Linux MD RAID and device-mapper. `MD` enables the menu, `BLK_DEV_MD` enables software RAID core, and `BLK_DEV_DM` enables the device-mapper core with a large menu of targets.
- Important configuration: many targets pull in algorithmic or subsystem dependencies via `select` (`RAID6_PQ`, async XOR/PQ, crypto hashes/ciphers, persistent-data, bio prison, audit, zoned block support). Several options are builtin-only or boot-path relevant, such as `MD_AUTODETECT` and `DM_INIT`.
- Risks/study notes: this file mixes mature, experimental, and deprecated features in one matrix (`MD_LLBITMAP`, `MD_BITMAP_FILE`, `DM_CACHE`, `DM_ERA`, `DM_CLONE`, `DM_SWITCH`, `DM_EBS`); `DM_RAID` depends on and selects MD personalities, so build/link behavior crosses the MD and DM halves of the directory.
