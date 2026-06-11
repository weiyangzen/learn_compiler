# Research: sources/bpf-next/drivers/mtd/nand/raw/nand_jedec.c

Source group: `group-002341-09be010d99be`
Grouped report: `Docs/researches/groups/group-002341-09be010d99be_research.md`

## `sources/bpf-next/drivers/mtd/nand/raw/nand_jedec.c`
- Purpose: JEDEC parameter-page detection and parsing for NANDs that expose `"JEDEC"` via `READID(0x40)`.
- Important symbols/configuration: `nand_jedec_detect()` reads up to `JEDEC_PARAM_PAGES` copies of the parameter page, validates them with `onfi_crc16()`, extracts model/geometry/OOB/LUN/plane/ECC requirement data, and sets `supports_read_cache` from optional command bits.
- Dependencies: generic read helpers (`nand_readid_op()`, `nand_read_param_page_op()`, `nand_read_data_op()`, `nand_change_read_column_op()`), `sanitize_string()`, JEDEC parameter structs, and `nanddev_set_ecc_requirements()`.
- Integration role: called from `nand_detect()` after table lookup fails or is incomplete; on success it populates `chip->parameters.model`, memory organization, bus width, and ECC requirements before the rest of scan continues.
- Risks: it rounds `pages_per_block` and `blocks_per_lun` with `fls()`-based power-of-two normalization, so malformed or non-power-of-two JEDEC values are coerced rather than preserved. Detection failures after a valid JEDEC ID mostly degrade to “not JEDEC” rather than hard-failing probe.
- Study notes: this path prefers `nand_read_data_op()` for subsequent parameter-page copies when the controller supports data-only reads; otherwise it uses `CHANGE READ COLUMN`. It is a parallel detection path to ONFI, not a post-processing step.
