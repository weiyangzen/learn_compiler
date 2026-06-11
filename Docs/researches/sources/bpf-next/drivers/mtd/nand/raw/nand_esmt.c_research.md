# Research: sources/bpf-next/drivers/mtd/nand/raw/nand_esmt.c

Source group: `group-002341-09be010d99be`
Grouped report: `Docs/researches/groups/group-002341-09be010d99be_research.md`

## `sources/bpf-next/drivers/mtd/nand/raw/nand_esmt.c`
- Purpose: ESMT manufacturer-specific detection/init hooks layered on top of the generic core.
- Important symbols/configuration: `esmt_nand_decode_id()` uses `nand_decode_ext_id()` and, for SLC parts with at least 5 ID bytes, derives ECC requirements from `id.data[4]`; `esmt_nand_init()` enables `NAND_BBM_FIRSTPAGE | NAND_BBM_SECONDPAGE | NAND_BBM_LASTPAGE`.
- Dependencies: generic decode helpers, `nanddev_set_ecc_requirements()`, and the manufacturer hook interface exported through `esmt_nand_manuf_ops`.
- Integration role: selected through the manufacturer table in `nand_ids.c`; it refines geometry/ECC expectations and broadens BBM search locations for known ESMT quirks.
- Risks: ECC extraction only covers a narrow SLC case and warns on unknown encodings by zeroing `step_size`; downstream ECC selection then depends on how the core handles missing requirements.
- Study notes: this file is intentionally small; the main behavioral impact is the BBM-page policy change, which affects bad-block scanning and BBT construction in the core.
