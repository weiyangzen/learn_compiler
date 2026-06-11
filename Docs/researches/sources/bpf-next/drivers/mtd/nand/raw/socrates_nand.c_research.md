# Research: sources/bpf-next/drivers/mtd/nand/raw/socrates_nand.c

Source group: `group-002344-f741213cd329`
Grouped report: `Docs/researches/groups/group-002344-f741213cd329_research.md`

## `sources/bpf-next/drivers/mtd/nand/raw/socrates_nand.c`
Simple OF-based NAND controller driver for the Socrates board FPGA interface.

- The hardware model is minimal: one MMIO register window where command/address/read/write operations are encoded into a 32-bit word using `FPGA_NAND_CMD_*`, `FPGA_NAND_ENABLE`, and `FPGA_NAND_DATA_SHIFT`.
- Legacy callbacks (`cmd_ctrl`, `read_byte`, `read_buf`, `write_buf`, `dev_ready`) are thin wrappers over `out_be32()`/`in_be32()` and a `FPGA_NAND_BUSY` status bit.
- `socrates_attach_chip` only supplies a default software Hamming algorithm when the chip requests soft ECC without an explicit algo.
- Integration is standard platform/DT MTD flow: `of_iomap`, `nand_controller_init`, `nand_scan`, `mtd_device_register`; compatible is `abb,socrates-nand`.
- Risks: no hardware ECC, no DMA/interrupt use, no explicit partition parsing, and command/data protocol is encoded ad hoc in register writes so portability depends entirely on this FPGA contract.
