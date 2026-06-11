# Research: sources/bpf-next/drivers/usb/storage/alauda.c

Source group: `group-003458-1917c346f7ea`
Grouped report: `Docs/researches/groups/group-003458-1917c346f7ea_research.md`

## `sources/bpf-next/drivers/usb/storage/alauda.c`
- Purpose: SCSI-to-vendor-protocol bridge for Alauda-based SmartMedia/xD card readers, including media detection, logical-to-physical block mapping, ECC handling, and block remapping.
- Important symbols: `struct alauda_media_info` tracks card geometry plus `lba_to_pba`/`pba_to_lba` maps; `struct alauda_info` stores per-port media state and sense data; `alauda_card_ids[]` provides geometry lookup from media signature byte; ECC tables are built by `nand_init_ecc()`.
- Core mechanics: `alauda_transport()` emulates a subset of SCSI (`INQUIRY`, `TEST_UNIT_READY`, `READ_CAPACITY`, `READ_10`, `WRITE_10`, `REQUEST_SENSE`, `ALLOW_MEDIUM_REMOVAL`); media changes are detected by `alauda_check_media()`, which can reinitialize capacity/maps and report `UNIT_ATTENTION`.
- Mapping logic: `alauda_read_map()` scans redundancy data for every physical block in a zone, validates parity/address fields, and populates translation tables; writes allocate a fresh unused PBA, patch block metadata/ECC, write the new block, then erase the old one.
- Dependencies: usb-storage core helpers (`usb_stor_probe1/2`, bulk/control transfer helpers, `fill_inquiry_response`, xfer-buf helpers), SCSI opcodes, and unusual-device tables from `unusual_alauda.h`.
- Risks: heavy reliance on reverse-engineered metadata semantics; many failures collapse to generic transport errors; several warnings use `printk()` and continue, which may mask partial corruption; `alauda_ensure_map_for_zone()` ignores the return value of `alauda_read_map()`.
- Study notes: this file contains a complete flash translation layer for older removable media rather than a thin transport shim.
