# Research: sources/bpf-next/drivers/spi/spi-fsl-spi.c

Source group: `group-003303-1a56dfe601f2`
Grouped report: `Docs/researches/groups/group-003303-1a56dfe601f2_research.md`

## `sources/bpf-next/drivers/spi/spi-fsl-spi.c`
- Purpose: primary Freescale SPI controller driver for classic MPC8xxx-style blocks, with CPU FIFO mode, CPM/QE BD mode, GRLIB variant support, and optional legacy platform registration.
- Important symbols: `fsl_spi_setup_transfer()` computes `SPMODE` and CPU-mode word marshaling; `fsl_spi_prepare_message()` rewrites large 8-bit CPU-mode transfers to 16/32-bit words for interrupt reduction; `fsl_spi_bufs()` dispatches to CPM or CPU data path; `fsl_spi_irq()` routes to `fsl_spi_cpm_irq()` or `fsl_spi_cpu_irq()`.
- Dependencies: shared Freescale SPI library/header, CPM helpers, OF/platform driver plumbing, optional SoC-specific boot CS register access.
- Integration role: top-level controller driver that combines common setup from `spi-fsl-lib.c` with transport-specific behavior from `spi-fsl-cpm.c`.
- Risks: message preparation can mutate `t->bits_per_word`, which is an optimization but also a semantic transformation. CPM mode rejects some LSB-first wider-than-8-bit cases and may coerce 16/32-bit transfers to 8-bit handling. Mode changes temporarily disable SPI and may glitch clocks, which is why speed changes inside a message are rejected.
- Study notes: GRLIB support is not just matching; it has separate shift rules, capability probing, native CS control, and maximum BPW detection.
