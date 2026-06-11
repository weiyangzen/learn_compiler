# Research: sources/bpf-next/drivers/mmc/host/meson-gx-mmc.c

Source group: `group-002318-2827c0881e4e`
Grouped report: `Docs/researches/groups/group-002318-2827c0881e4e_research.md`

## `sources/bpf-next/drivers/mmc/host/meson-gx-mmc.c`
- Purpose: Amlogic GX/GXL/GXM/AXG SD/eMMC driver using either descriptor-chain DMA directly into system memory or a bounce/SRAM buffer fallback.
- Important symbols: `struct meson_host` contains clock objects, MMIO base, request command pointer, pinctrl-based clock gating support, bounce buffer/descriptors, and SoC-specific clock-bit metadata in `struct meson_mmc_data`; descriptor entries use `struct sd_emmc_desc`.
- Configuration behavior: clock setup is modeled through a runtime-created mux/divider clock tree; command descriptors encode response/data mode in `CMD_CFG_*`; transfer mode selection uses `host_cookie` flags to decide descriptor-chain DMA vs bounce-buffer mode, with forced bounce mode when `amlogic,dram-access-quirk` is present.
- Dependencies: MMC core hooks including `pre_req/post_req`, tuning, busy detection, SDIO IRQ, voltage switching, DMA mapping APIs, pinctrl, regulators, reset, DT clock inputs `clkin0/1`, and platform resources/IRQs.
- Integration role: probe initializes clocks and config registers, allocates DMA-coherent buffers, selects SoC timing metadata from DT, and registers a threaded IRQ-based command sequencer that chains `sbc -> cmd -> stop`.
- Risks/study notes: the driver mixes descriptor DMA and local bounce-buffer copies, so `host_cookie` state and pre/post request coverage are central; clock gating is intentionally unusual because the controller clock also feeds internal logic, with pinmux-based gating preferred over setting `CFG_STOP_CLOCK`. The code warns and disables descriptor DMA for misaligned SG offsets or block-size-incompatible segments, which is an important performance/debugging pivot.
