# Research: sources/bpf-next/drivers/mtd/nand/raw/brcmnand/brcmnand.c

Source group: `group-002336-5e09ee3015fa`
Grouped report: `Docs/researches/groups/group-002336-5e09ee3015fa_research.md`

## `sources/bpf-next/drivers/mtd/nand/raw/brcmnand/brcmnand.c`
- Purpose: main Broadcom BRCMNAND controller driver, supporting many hardware revisions, ECC/OOB layout setup, raw command execution, PIO and DMA/EDU page transfers, suspend/resume, and multi-chip-select registration.
- Important symbols: `struct brcmnand_controller` is the central state object for registers, revision-dependent layouts, IRQ/DMA/EDU resources, and host list; `struct brcmnand_host` models one NAND CS; `struct brcmnand_cfg` mirrors programmed geometry/ECC settings.
- Revision abstraction: large tables (`brcmnand_regs_v*`, `flash_dma_regs_v*`, CS offset arrays) plus `brcmnand_revision_init()` encode register layout, max sizes, features, ECC bitfields, and command-shift quirks per controller version.
- Command/data path: v5+ uses low-level `exec_op` by emitting LL op words (`brcmnand_low_level_op()`); older controllers translate a limited subset of NAND operations through `native_cmd_conv[]`. Read/write page paths use 512-byte flash-cache chunks, with optional FLASH_DMA or EDU acceleration.
- ECC/OOB handling: only on-host HW ECC is supported; `brcmnand_setup_dev()` derives ECC geometry from DT strap or NAND requirements, programs controller config, and `brcmstb_choose_ecc_layout()` installs Hamming/BCH OOB layouts. Raw page/oob operations temporarily disable controller ECC.
- SoC integration: generic `brcmnand_soc` hooks allow custom interrupt ack/enable, APB/cache preparation, direct data-bus reads, and non-MMIO register access; this is how BCMA, BCM6368, BCMBCA, and iProc reuse the core.
- Power/write-protect: module parameter `wp_on` controls how NAND_WP is managed around erase/program; suspend/resume caches per-CS config and transport-engine state, then restores and resets chips.
- Dependencies: NAND core, MTD partitioning, DT child CS nodes `"brcm,nandcs"`, DMA mapping, clocks, platform resources, and optional platform data fallback.
- Risks/study notes: file is highly revision-conditional and mixes legacy and modern NAND APIs; `disable_ctrl_irqs()` nulls `flash_dma_base` when falling back to poll mode, which permanently disables DMA for the session; erased-page verification is software-only for controller versions before 7.2; many paths depend on correct OOB sector sizing and ECC level encoding.
