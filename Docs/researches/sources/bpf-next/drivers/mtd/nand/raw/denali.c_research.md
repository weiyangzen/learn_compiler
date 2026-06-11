# Research: sources/bpf-next/drivers/mtd/nand/raw/denali.c

Source group: `group-002337-7db5e85b7de6`
Grouped report: `Docs/researches/groups/group-002337-7db5e85b7de6_research.md`

## `sources/bpf-next/drivers/mtd/nand/raw/denali.c`
- Purpose: shared core for Denali NAND controllers, abstracting host interface style, IRQ/DMA/PIO transfers, ECC configuration, raw/OOB page layout, timing setup, and chip registration.
- Important symbols/config:
  - Host access abstraction: `host_read/host_write` point to direct or indexed implementations.
  - IRQ/completion state is in `struct denali_controller`; per-chip/per-bank state is in `struct denali_chip` / `struct denali_chip_sel`.
  - Data paths split into raw helpers (`denali_read_raw`, `denali_write_raw`), page ECC helpers (`denali_read_page`, `denali_write_page`), and generic op execution (`denali_exec_op`).
  - ECC handling has two models: `DENALI_CAP_HW_ECC_FIXUP` for summarized hardware correction info, otherwise software fixup from per-error registers.
- Dependencies/integration:
  - Depends on `denali.h` register ABI, raw NAND core, DMA mapping, IRQs, MTD OOB layout, and frontend-specific capability tables.
  - `denali_init()` initializes controller-wide runtime state; `denali_chip_init()` binds one NAND chip and registers its MTD device.
  - Shared by both DT and PCI frontends.
- Risks:
  - `denali_hw_ecc_fixup()` only increments corrected stats by the controller-reported maximum per sector, not total corrected bits; the code calls this a compromise.
  - `denali_exec_waitrdy()` ignores per-instruction timeout values and instead uses the generic IRQ wait timeout path.
  - Raw payload/OOB transfer helpers are highly layout-sensitive around `oob_skip_bytes`, especially for interleaved ECC and BBM preservation.
- Study notes: read in layers: `denali_init()` for controller policy, `denali_chip_init()` for NAND integration, `denali_page_xfer()` for DMA/PIO choice, then the ECC fixup functions. This file is the real behavior center; DT/PCI files are mostly transport wrappers.
