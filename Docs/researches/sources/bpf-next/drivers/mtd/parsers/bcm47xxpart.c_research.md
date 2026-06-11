# Research: sources/bpf-next/drivers/mtd/parsers/bcm47xxpart.c

Source group: `group-002346-d18be541457b`
Grouped report: `Docs/researches/groups/group-002346-d18be541457b_research.md`

## `sources/bpf-next/drivers/mtd/parsers/bcm47xxpart.c`
Purpose: Broadcom BCM47xx flash parser that scans erase blocks for bootloader/filesystem magics and emits MTD partitions. Key symbols: `BCM47XXPART_MAX_PARTS`, `BCM47XXPART_BYTES_TO_READ`, many vendor magics, `trx_header`, `bcm47xxpart_bootpartition()`, `bcm47xxpart_parse()`. Dependencies/integration: uses `mtd_read()`, `mtd_is_bitflip()`, `bcm47xx_nvram_getenv()`, OF match `"brcm,bcm947xx-cfe-partitions"`, and assigns TRX partitions parser type `"trx"` for the active boot image. Risks/study notes: scan heuristics are magic/offset based, `trx_parts` stores only two TRX indices, partition sizes are inferred by next offset rather than validated image lengths, and the hard stop at `0x2000000` is BCM47XX-specific.
