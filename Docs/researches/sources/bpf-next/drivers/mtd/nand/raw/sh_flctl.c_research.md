# Research: sources/bpf-next/drivers/mtd/nand/raw/sh_flctl.c

Source group: `group-002344-f741213cd329`
Grouped report: `Docs/researches/groups/group-002344-f741213cd329_research.md`

## `sources/bpf-next/drivers/mtd/nand/raw/sh_flctl.c`
Implements the SuperH/Renesas FLCTL raw NAND controller as a legacy `nand_chip` driver with optional host-side 4-bit ECC and optional FIFO DMA.

- Core flow is split between low-level register helpers (`set_addr`, `set_cmd_regs`, FIFO wait/read/write helpers, `start_translation`) and high-level NAND command handlers (`flctl_cmdfunc`, `execmd_read_page_sector`, `execmd_write_page_sector`, OOB variants).
- ECC support is hard-coded around 512-byte steps, 10 ECC bytes, strength 4, with custom OOB layouts and bad-block patterns (`flctl_4secc_*`, `flctl_chip_attach_chip`); small-page and large-page devices get different OOB placement.
- DMA is optional and platform-data-driven (`flctl_setup_dma`), only enabled if both TX/RX slave IDs exist; failures intentionally fall back to PIO in `read_fiforeg`/`write_ec_fiforeg`.
- Integration points are Linux MTD raw NAND legacy callbacks (`read_byte`, `read_buf`, `write_buf`, `select_chip`, `cmdfunc`), runtime PM, and a minimal DT match table (`renesas,shmobile-flctl-sh7372`) converted into `sh_flctl_platform_data`.
- Main risks: old-style command engine with many busy-wait loops and fixed timeouts, ECC correction mutates `done_buff` in place, empty-page detection for uncorrectable ECC is heuristic, and DMA setup is all-or-nothing with limited recovery beyond channel release.
