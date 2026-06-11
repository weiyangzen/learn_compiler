# Research: sources/bpf-next/include/linux/mtd/bbm.h

Source group: `group-003788-99ed5c8cc96b`
Grouped report: `Docs/researches/groups/group-003788-99ed5c8cc96b_research.md`

## `sources/bpf-next/include/linux/mtd/bbm.h`
- NAND/OneNAND bad-block-management definitions, especially flash bad-block-table (BBT) descriptors and generic BBM bookkeeping.
- Important symbols: `struct nand_bbt_descr`, `struct bbm_info`, option flags like `NAND_BBT_USE_FLASH`, `NAND_BBT_CREATE`, `NAND_BBT_NO_OOB`, `NAND_BBT_DYNAMICSTRUCT`, and `onenand_default_bbt()`.
- Integration role: NAND drivers and generic MTD code use these descriptors to locate, create, persist, and interpret bad-block tables.
- Risks/study notes: many flags alter on-flash format and OOB usage, so incompatible combinations can corrupt discoverability. Multi-chip support is fixed at `NAND_MAX_CHIPS`, and version/pattern offsets are part of the persisted format.
