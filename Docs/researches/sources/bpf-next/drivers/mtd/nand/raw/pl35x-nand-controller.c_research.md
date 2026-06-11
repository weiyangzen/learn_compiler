# Research: sources/bpf-next/drivers/mtd/nand/raw/pl35x-nand-controller.c

Source group: `group-002343-d97f6f6def63`
Grouped report: `Docs/researches/groups/group-002343-d97f6f6def63_research.md`

## `sources/bpf-next/drivers/mtd/nand/raw/pl35x-nand-controller.c`
- Purpose: full NAND controller driver for ARM PL35X/PL353 SMC, with `exec_op` support, per-chip timing setup, and optional host Hamming ECC read/write paths.
- Important symbols: `struct pl35x_nandc` owns config/data register windows and a chip list; `pl35x_nfc_exec_op()` uses a NAND op parser; `pl35x_nand_read_page_hwecc()` / `write_page_hwecc()` implement the controller-specific ECC_LAST sequencing; `pl35x_nand_attach_chip()` selects soft/on-die/on-host ECC modes and OOB layout.
- Dependencies/integration: pulls config registers from the AMBA parent, data regs from the platform device, uses a `memclk` clock to derive controller timings, scans DT child chips by `reg`, and registers each MTD separately.
- Risks/study notes: timing code encodes empirical hardware quirks directly (`tREA=1`, extra `tRC` cycle in fast SDR modes); `of_clk_get_by_name(..., "memclk")` is acquired in `setup_interface()` and not released in this file; controller is hard-limited to `PL35X_NAND_MAX_CS == 1` even though much of the code is written with generic list/per-chip structure.
