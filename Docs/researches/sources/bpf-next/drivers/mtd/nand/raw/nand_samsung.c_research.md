# Research: sources/bpf-next/drivers/mtd/nand/raw/nand_samsung.c

Source group: `group-002342-118150e15904`
Grouped report: `Docs/researches/groups/group-002342-118150e15904_research.md`

## `sources/bpf-next/drivers/mtd/nand/raw/nand_samsung.c`
- Purpose/integration: Samsung ID decoder and init hook. It extracts page/OOB/block geometry and ECC requirements from Samsung-specific ID formats, then sets bad-block-marker policy flags.
- Important symbols/deps: `samsung_nand_decode_id()`, `samsung_nand_init()`, `samsung_nand_manuf_ops`. Uses `nand_decode_ext_id()`, `nand_is_slc()`, `nanddev_set_ecc_requirements()`, and Samsung-specific 6-byte ID decoding for newer non-SLC parts.
- Risks/study notes: geometry/ECC decoding relies on exact ID bit layouts; unexpected encodings only warn and may leave incomplete requirements. Special SLC quirks include forcing 1-bit ECC for `0xDC` and disabling subpage writes for certain `0xF1` 21nm parts.
