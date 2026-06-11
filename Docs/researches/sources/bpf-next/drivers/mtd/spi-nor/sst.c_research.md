# Research: sources/bpf-next/drivers/mtd/spi-nor/sst.c

Source group: `group-002348-3405eeec2270`
Grouped report: `Docs/researches/groups/group-002348-3405eeec2270_research.md`

## `sources/bpf-next/drivers/mtd/spi-nor/sst.c`
- Purpose: SST manufacturer support, mainly special write sequencing for older SST byte/AAI programming parts and custom locking behavior for SST26VF devices.
- Important symbols: `SST_WRITE` marks parts that need `sst_nor_write()` instead of the generic MTD write path; `sst_nor_write_data()` switches between `SPINOR_OP_BP` and `SPINOR_OP_AAI_WP`; `sst26vf_nor_locking_ops` only supports full-chip unlock via `spi_nor_global_block_unlock()`.
- Dependencies: uses generic SPI-NOR helpers from `core.h` for prep/lock, write enable/disable, controller I/O, and lock registration.
- Integration role: `sst_nor_fixups.late_init` swaps in the custom write function based on `mfr_flags`; `sst26vf_nor_fixups` installs vendor locking ops for the SST26VF family.
- Risks: `sst_nor_write()` is stateful (`nor->sst_write_second`) and depends on exact command ordering and WEL behavior; partial or interrupted writes are sensitive. SST26VF lock support is intentionally limited, so callers expecting range lock/unlock get `-EOPNOTSUPP` or `-EINVAL`.
- Study notes: the parts table is mostly declarative; the real behavior difference is that some SST chips cannot use the normal page-program path and must alternate one-byte and AAI two-byte transactions.
