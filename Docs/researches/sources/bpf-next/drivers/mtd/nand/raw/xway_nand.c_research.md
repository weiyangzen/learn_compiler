# Research: sources/bpf-next/drivers/mtd/nand/raw/xway_nand.c

Source group: `group-002345-dcdda060a803`
Grouped report: `Docs/researches/groups/group-002345-dcdda060a803_research.md`

## `sources/bpf-next/drivers/mtd/nand/raw/xway_nand.c`
- Purpose/integration: platform `builtin_platform_driver` for Lantiq XWAY raw NAND via EBU; programs `EBU_ADDSEL1`, `LTQ_EBU_BUSCON1`, `EBU_NAND_CON`, wires legacy `nand_chip` callbacks (`xway_cmd_ctrl`, `xway_dev_ready`, buffer ops, `xway_select_chip`), defaults DT `lantiq,cs` to CS0 and sets software Hamming ECC in `xway_attach_chip()`.
- Dependencies/risks/study: depends on `linux/mtd/rawnand.h`, platform/OF APIs, and SoC helpers like `ltq_ebu_w32*`, `ebu_lock`; busy-wait loops in `xway_cmd_ctrl()` and manual lock/unlock around chip-select are timing/concurrency sensitive, and `BUG()` on invalid chip select makes assumptions about single-chip use.
