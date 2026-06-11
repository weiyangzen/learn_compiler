# Research: sources/bpf-next/drivers/mtd/nand/raw/nand_ids.c

Source group: `group-002341-09be010d99be`
Grouped report: `Docs/researches/groups/group-002341-09be010d99be_research.md`

## `sources/bpf-next/drivers/mtd/nand/raw/nand_ids.c`
- Purpose: the static NAND identification database and manufacturer registry used by generic detection.
- Important symbols/configuration: `nand_flash_ids[]` mixes full-ID entries, legacy ID entries, and extended-ID entries; `nand_manufacturer_descs[]` maps manufacturer IDs to names and optional hook tables; `nand_get_manufacturer_desc()` is the exported lookup helper.
- Dependencies: `internals.h` macros like `LEGACY_ID_NAND`, `EXTENDED_ID_NAND`, `NAND_ECC_INFO`, and manufacturer hook symbols from vendor files.
- Integration role: `nand_detect()` in `nand_base.c` consults this file first. Full-ID entries are intentionally placed before generic IDs so the most specific match wins.
- Risks: ordering is semantic, not cosmetic; adding a generic entry above a full-ID match can regress detection. Geometry/ECC hints in the table are effectively ABI for probe results.
- Study notes: full-ID entries capture modern exceptions that cannot be described by old extended-ID decoding. The manufacturer table is also where vendor hook availability becomes visible to the core.
