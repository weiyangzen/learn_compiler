# Research: sources/bpf-next/drivers/mmc/host/litex_mmc.c

Source group: `group-002318-2827c0881e4e`
Grouped report: `Docs/researches/groups/group-002318-2827c0881e4e_research.md`

## `sources/bpf-next/drivers/mmc/host/litex_mmc.c`
- Purpose: driver for LiteX LiteSDCard gateware, using memory-mapped command/data engines plus a DMA-style reader/writer block.
- Important symbols: `struct litex_mmc_host` stores MMIO windows for PHY/core/reader/writer/IRQ blocks, a coherent fallback buffer, cached responses, RCA state, and flags for early bus-width injection; `litex_mmc_send_cmd()` centralizes command submission, optional interrupt wait, response capture, and data-event completion.
- Configuration behavior: command response and transfer encodings are expressed with `SD_CTL_*` enums; the driver forces 4-bit mode by injecting `APP_CMD` + `SET_BUS_WIDTH` before the first data transfer because the hardware only supports 4-bit width.
- Dependencies: LiteX MMIO helpers, MMC core, DT resources named `"phy"`, `"core"`, `"reader"`, `"writer"`, optional `"irq"`, DMA API for SG mapping, coherent allocation, and optional polling fallback when IRQ setup fails.
- Integration role: platform probe wires clocks, DMA mask, coherent buffer, MMIO regions, IRQ/polling mode, regulator OCR defaults, and host capabilities (`CMD23`, busy support, no SDIO/no MMC/no write protect).
- Risks/study notes: `litex_mmc_do_dma()` unconditionally maps the SG list and later always unmaps it, even when the transfer falls back to the internal coherent buffer; correctness depends on DMA API tolerating the “map SG, but not always use mapped address directly” pattern. Bus-width state is cached and invalidated on card removal or command failure, so command sequencing matters.
