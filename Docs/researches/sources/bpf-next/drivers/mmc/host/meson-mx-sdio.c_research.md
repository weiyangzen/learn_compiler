# Research: sources/bpf-next/drivers/mmc/host/meson-mx-sdio.c

Source group: `group-002318-2827c0881e4e`
Grouped report: `Docs/researches/groups/group-002318-2827c0881e4e_research.md`

## `sources/bpf-next/drivers/mmc/host/meson-mx-sdio.c`
- Purpose: older Meson6/8/8b SDIO/MMC host driver for the multi-slot SDIO controller, currently registering only the first `mmc-slot` child node due to MMC core limitations.
- Important symbols: `struct meson_mx_mmc_host` tracks controller-side regmap/IRQ/timer plus one selected slot and active request state; command sequencing uses `meson_mx_mmc_start_cmd()`, hard IRQ `meson_mx_mmc_irq()`, and timer-based timeout recovery.
- Configuration behavior: command formatting is very protocol-specific, with response bit counts encoded directly into `SEND`; data packet sizing is placed in `EXT_DATA_RW_NUMBER_MASK`; a small local clock tree is registered using a fixed `/2` clock plus a divider clock sourced from `"clkin"`.
- Dependencies: regmap MMIO, common clock framework, OF child platform-device creation for `"mmc-slot"`, DMA mapping, timer API, MMC core, and GPIO-based card-detect/write-protect helpers.
- Integration role: the controller device owns shared registers/IRQ/clock, while a synthesized child platform device supplies the MMC slot node used for `devm_mmc_alloc_host()` and MMC property parsing.
- Risks/study notes: only the first `mmc-slot` child is supported, explicitly dropping additional slots. DMA mapping validates only the first SG entry’s alignment but then maps the whole list and programs only a single DMA base address, so practical use likely depends on the MMC layer presenting a single contiguous SG entry.
