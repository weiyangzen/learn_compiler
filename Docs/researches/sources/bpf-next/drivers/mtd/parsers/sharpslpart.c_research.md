# Research: sources/bpf-next/drivers/mtd/parsers/sharpslpart.c

Source group: `group-002346-d18be541457b`
Grouped report: `Docs/researches/groups/group-002346-d18be541457b_research.md`

## `sources/bpf-next/drivers/mtd/parsers/sharpslpart.c`
Purpose: Sharp SL NAND partition parser that reconstructs the vendor FTL mapping from OOB metadata, then reads logical partition info blocks to emit `smf`, `root`, and `home`. Important symbols: OOB byte positions, `sharpsl_ftl`, `sharpsl_nand_get_logical_num()`, `sharpsl_nand_init_ftl()`, `sharpsl_nand_read_laddr()`, `sharpsl_nand_read_partinfo()`. Dependencies/integration: relies on OOB layout exposing bytes 8..15, `mtd_read_oob()`, eraseblock math helpers, and hardcoded logical addresses for two partition tables. Risks/study notes: only works if the NAND OOB free layout matches Sharp expectations, FTL reconstruction ignores duplicate logical mappings after first seen, and partition table validation is strict on magic/order continuity.
