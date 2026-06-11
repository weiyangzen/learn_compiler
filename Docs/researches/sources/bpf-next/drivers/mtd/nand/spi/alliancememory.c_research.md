# Research: sources/bpf-next/drivers/mtd/nand/spi/alliancememory.c

Source group: `group-002345-dcdda060a803`
Grouped report: `Docs/researches/groups/group-002345-dcdda060a803_research.md`

## `sources/bpf-next/drivers/mtd/nand/spi/alliancememory.c`
- Purpose/integration: registers AllianceMemory manufacturer ID `0x52`, defines cache op variants, OOB layout via `am_ooblayout`, status decoding via `am_ecc_get_status()`, and one chip entry `AS5F34G04SND`.
- Dependencies/risks/study: ECC/OOB sizing is inferred from `mtd->oobsize` (`64/128/256` only), so unsupported OOB sizes fail with `-EINVAL`; comments admit uncertainty around BBM bytes and protected/unprotected OOB chunks.
