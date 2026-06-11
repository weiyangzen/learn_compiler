# Research: sources/bpf-next/drivers/mtd/ssfdc.c

Source group: `group-002348-3405eeec2270`
Grouped report: `Docs/researches/groups/group-002348-3405eeec2270_research.md`

## `sources/bpf-next/drivers/mtd/ssfdc.c`
- Purpose: read-only Flash Translation Layer for SSFDC/SmartMedia cards on top of raw NAND MTD, exposing them as block-translation devices.
- Important symbols: `struct ssfdcr_record` stores block-translation state; `get_valid_cis_sector()` detects SSFDC formatting from the CIS/IDI signature; `get_logical_address()` parses/parity-checks logical block numbers from OOB; `build_logical_block_map()` constructs the logical-to-physical block map; `ssfdcr_readsect()` serves sector reads through `mtd_blktrans`.
- Dependencies: uses raw MTD/NAND interfaces (`mtd_read`, `mtd_read_oob`, `mtd_block_isbad`) and the `mtd_blktrans` framework for block emulation.
- Integration role: module init registers `ssfdcr_tr`; `ssfdcr_add_mtd()` auto-detects eligible NAND devices and creates a read-only block device with synthesized CHS geometry.
- Risks: the format logic is old and narrow. The `get_valid_cis_sector()` loop comment says “first GOOD block,” but the code reads only when `mtd_block_isbad()` is true, which looks suspicious and is worth validating. Mapping assumes fixed SmartMedia geometry constants and OOB layout.
- Study notes: read path is simple once the map exists; most complexity is in SmartMedia metadata decoding from OOB and deriving a DOS-like geometry.
