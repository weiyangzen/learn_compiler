# Research: sources/bpf-next/drivers/mtd/nand/spi/otp.c

Source group: `group-002345-dcdda060a803`
Grouped report: `Docs/researches/groups/group-002345-dcdda060a803_research.md`

## `sources/bpf-next/drivers/mtd/nand/spi/otp.c`
- Purpose/integration: generic SPI-NAND OTP support: computes OTP sizes, bounds-checks against vendor-provided layouts, performs raw page-based OTP read/write through `spinand_read_page()`/`spinand_write_page()`, and wires MTD OTP callbacks in `spinand_set_mtd_otp_ops()`.
- Dependencies/risks/study: depends on `spinand->fact_otp` / `user_otp` layout+ops being populated by vendor tables and on `CFG_OTP_ENABLE` toggling; `spinand_otp_rw()` writes through `req.databuf.in` even for writes after casting away const, so request-field conventions are worth confirming from `nand_page_io_req`.
