# Research: sources/bpf-next/drivers/mtd/nand/raw/lpc32xx_mlc.c

Source group: `group-002339-715de8a425ee`
Grouped report: `Docs/researches/groups/group-002339-715de8a425ee_research.md`

## `sources/bpf-next/drivers/mtd/nand/raw/lpc32xx_mlc.c`
- Purpose: driver for the LPC32xx MLC NAND controller, using controller-managed auto encode/decode and optional DMA.
- Important symbols: `struct lpc32xx_nand_host` stores clock, IRQ completions for NAND/controller readiness, optional DMA resources, and scratch buffers; `lpc32xx_nand_setup()` resets/configures timing and interrupts; `lpc32xx_read_page()` and `lpc32xx_write_page_lowlevel()` operate in 512-byte subpages using controller auto-decode/encode commands.
- ECC/configuration: on-host ECC only in `lpc32xx_nand_attach_chip()`, fixed at 512-byte steps, strength 4, 10 ECC bytes per step; custom OOB layout places ECC bytes at the end of each 16-byte chunk. Static BBT descriptors reserve absolute flash pages and avoid OOB markers.
- Dependencies: requires DT timing properties (`nxp,tcea-delay`, `nxp,busy-delay`, etc.), one IRQ, clock, optional WP GPIO, and optionally DMA. It still uses legacy NAND hooks (`cmd_ctrl`, `dev_ready`, `waitfunc`).
- Integration role: older-style raw NAND driver that relies on legacy callbacks rather than `exec_op`, but still uses `attach_chip` to finalize ECC setup.
- Risks: `use_dma` is a global runtime knob left disabled by default due to documented performance loss; `write_oob` is effectively unsupported because automatic ECC conflicts with pure OOB writes; BBT pages are hard-coded. DMA completion waits do not check timeout return values beyond proceeding.
- Study notes: the comments are unusually valuable here; they explain why DMA is disabled and how the controller’s internal buffering dominates transfer cost.
