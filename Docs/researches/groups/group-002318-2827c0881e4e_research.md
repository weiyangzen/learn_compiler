## `sources/bpf-next/drivers/mmc/host/dw_mmc.h`
- Purpose: shared register map, state definitions, host structures, DMA abstraction, and variant hooks for the Synopsys DesignWare MMC host driver family.
- Important symbols: `struct dw_mci` is the central runtime state with request/data pointers, event bits, timers, clocks, FIFO helpers, DMA mode selection, quirks, and locking rules documented inline; `struct dw_mci_dma_ops` abstracts internal/external DMA engines; `struct dw_mci_drv_data` carries SoC-specific hooks such as `init`, `set_ios`, tuning, voltage switching, timeout handling, and reset.
- Configuration surface: register offsets (`SDMMC_*`), bitfields (`SDMMC_CTRL_*`, `SDMMC_CMD_*`, `SDMMC_INT_*`, etc.), version IDs (`DW_MMC_240A`, `DW_MMC_280A`), transfer modes (`PIO`, `IDMAC`, `EDMAC`), and quirks like extended timeout or forced 32-bit FIFO access on 64-bit FIFOs.
- Dependencies: MMC core types, scatterlists, DMAengine, reset framework, timers/workqueues, and optional fault-injection support; inline FIFO accessors rely on raw MMIO semantics and careful endianness preservation.
- Integration role: this header defines the ABI between the core DesignWare implementation and per-platform glue drivers, especially around DMA callbacks and `drv_data` hooks.
- Risks/study notes: the inline locking/order comments are critical because ISR-to-bottom-half synchronization depends on event-bit ordering and barriers; also note the overloaded interrupt bit 10 (`HTO` vs `VOLT_SWITCH`) and the special 64-bit FIFO-on-32-bit-access workaround helpers.

## `sources/bpf-next/drivers/mmc/host/jz4740_mmc.c`
- Purpose: MMC/SD controller driver for Ingenic JZ47xx/X1000 SoCs, supporting both PIO and DMA paths with a small threaded-IRQ-driven state machine.
- Important symbols: `struct jz4740_mmc_host` tracks controller version, request state, IRQ mask, timeout timer, SG iterator, and DMA channels; the request flow is split across `jz4740_mmc_request()`, hard IRQ `jz_mmc_irq()`, and threaded worker `jz_mmc_irq_worker()`.
- Configuration and version handling: `enum jz4740_mmc_version` gates IMASK/IREG width, integrated DMA register usage on JZ4780+, low-power mode tuning, and clock-rate quirks such as capping JZ4760 to 24 MHz.
- Dependencies: MMC core hooks (`request`, `pre_req`, `post_req`, `set_ios`, SDIO IRQ, voltage switch), DMAengine SG mapping, regulators, pinctrl PM, DT match data, and GPIO-backed card-detect/write-protect helpers.
- Integration role: this is a standalone platform driver that parses DT/MMC properties, acquires DMA channels opportunistically, registers a threaded IRQ, and exposes a conventional `mmc_host_ops` implementation to the core.
- Risks/study notes: timeout handling mixes polling and interrupt wakeups via `host->waiting` and a timer bit, so ordering bugs would be subtle; DMA descriptors are prepared either in `pre_req` or on-demand, making `host_cookie` transitions important; the PIO data paths assume word-oriented FIFO semantics and include an explicit workaround for “one word more in the fifo”.

## `sources/bpf-next/drivers/mmc/host/litex_mmc.c`
- Purpose: driver for LiteX LiteSDCard gateware, using memory-mapped command/data engines plus a DMA-style reader/writer block.
- Important symbols: `struct litex_mmc_host` stores MMIO windows for PHY/core/reader/writer/IRQ blocks, a coherent fallback buffer, cached responses, RCA state, and flags for early bus-width injection; `litex_mmc_send_cmd()` centralizes command submission, optional interrupt wait, response capture, and data-event completion.
- Configuration behavior: command response and transfer encodings are expressed with `SD_CTL_*` enums; the driver forces 4-bit mode by injecting `APP_CMD` + `SET_BUS_WIDTH` before the first data transfer because the hardware only supports 4-bit width.
- Dependencies: LiteX MMIO helpers, MMC core, DT resources named `"phy"`, `"core"`, `"reader"`, `"writer"`, optional `"irq"`, DMA API for SG mapping, coherent allocation, and optional polling fallback when IRQ setup fails.
- Integration role: platform probe wires clocks, DMA mask, coherent buffer, MMIO regions, IRQ/polling mode, regulator OCR defaults, and host capabilities (`CMD23`, busy support, no SDIO/no MMC/no write protect).
- Risks/study notes: `litex_mmc_do_dma()` unconditionally maps the SG list and later always unmaps it, even when the transfer falls back to the internal coherent buffer; correctness depends on DMA API tolerating the “map SG, but not always use mapped address directly” pattern. Bus-width state is cached and invalidated on card removal or command failure, so command sequencing matters.

## `sources/bpf-next/drivers/mmc/host/loongson2-mmc.c`
- Purpose: Loongson-2K family MMC/SDIO/eMMC host driver with per-SoC pdata hooks covering register layout scope, DMA implementation, data-byte reordering quirks, timeout workarounds, and CMD48 suppression.
- Important symbols: `struct loongson2_mmc_host` holds active request/state, regmap, resource/clock, DMA resources, bus width, and SoC-specific `pdata`; `enum loongson2_mmc_state` models response/data completion ordering; `struct loongson2_mmc_pdata` is the main variation point for 0300/0500/1000/2000.
- Configuration surface: the file defines a large register/bitfield map, two DMA models (external DMAengine vs internal descriptor DMA), a DLL/DDR setup path for DDR50/MMC DDR52, and SoC routing register programming for external DMA selection.
- Dependencies: regmap-backed MMIO, MMC core and SDIO signaling, regulators, DMAengine or coherent descriptor DMA, DT match data, optional clock-frequency property for ACPI-style cases, and threaded IRQ handling.
- Integration role: probe selects pdata from `of_match`, requests resources, sets up DMA/clock/IRQ infrastructure, parses MMC properties, and exposes generic MMC ops with SDIO IRQ ack support.
- Risks/study notes: the threaded IRQ worker unmaps SG on every completion path before checking whether DMA is actually complete, while the hard IRQ uses `host->dma_complete` to defer finalization; understanding whether double-unmap or early-unmap is avoided depends on the surrounding DMA semantics. Reordering helpers mutate DMA buffers in place for specific commands (`ACMD13/22/51`, `CMD30`, `SD_SWITCH`), which is protocol-specific and easy to miss during debugging.

## `sources/bpf-next/drivers/mmc/host/meson-gx-mmc.c`
- Purpose: Amlogic GX/GXL/GXM/AXG SD/eMMC driver using either descriptor-chain DMA directly into system memory or a bounce/SRAM buffer fallback.
- Important symbols: `struct meson_host` contains clock objects, MMIO base, request command pointer, pinctrl-based clock gating support, bounce buffer/descriptors, and SoC-specific clock-bit metadata in `struct meson_mmc_data`; descriptor entries use `struct sd_emmc_desc`.
- Configuration behavior: clock setup is modeled through a runtime-created mux/divider clock tree; command descriptors encode response/data mode in `CMD_CFG_*`; transfer mode selection uses `host_cookie` flags to decide descriptor-chain DMA vs bounce-buffer mode, with forced bounce mode when `amlogic,dram-access-quirk` is present.
- Dependencies: MMC core hooks including `pre_req/post_req`, tuning, busy detection, SDIO IRQ, voltage switching, DMA mapping APIs, pinctrl, regulators, reset, DT clock inputs `clkin0/1`, and platform resources/IRQs.
- Integration role: probe initializes clocks and config registers, allocates DMA-coherent buffers, selects SoC timing metadata from DT, and registers a threaded IRQ-based command sequencer that chains `sbc -> cmd -> stop`.
- Risks/study notes: the driver mixes descriptor DMA and local bounce-buffer copies, so `host_cookie` state and pre/post request coverage are central; clock gating is intentionally unusual because the controller clock also feeds internal logic, with pinmux-based gating preferred over setting `CFG_STOP_CLOCK`. The code warns and disables descriptor DMA for misaligned SG offsets or block-size-incompatible segments, which is an important performance/debugging pivot.

## `sources/bpf-next/drivers/mmc/host/meson-mx-sdhc-clkc.c`
- Purpose: helper that registers the Meson MX SDHC internal clock controller as Linux clocks rather than hard-coding divider/mux writes in the MMC driver.
- Important symbols: `struct meson_mx_sdhc_clkc` groups a source mux, divider, and four gate clocks (`mod`, `tx`, `rx`, `sd`); `meson_mx_sdhc_register_clkc()` wires them all up and exports the gate clocks via `clk_bulk_data`.
- Configuration behavior: source parents come from firmware names `clkin0..3`; the divider uses a custom `clk_div_table` rather than a pure linear divider, reflecting hardware-supported values.
- Dependencies: common clock framework, MMIO base, and register definitions from `meson-mx-sdhc.h`.
- Integration role: this file is effectively infrastructure for `meson-mx-sdhc-mmc.c`, allowing that driver to enable/disable grouped clocks and set SD clock rates through standard CCF APIs.
- Risks/study notes: parent/gate naming conventions (`<dev>#src_sel`, `#div`, `#mod_clk_on`, etc.) become part of the internal integration contract; any mismatch in bulk clock ordering would directly affect the host driver because it indexes `clk_bulk_data` slots numerically.

## `sources/bpf-next/drivers/mmc/host/meson-mx-sdhc-mmc.c`
- Purpose: Meson6/8/8b/8m2 SDHC host driver using regmap, platform-specific PDMA programming, and threaded IRQ completion with runtime-configured clocks from the companion clock-controller helper.
- Important symbols: `struct meson_mx_sdhc_host` stores active request/command/error state, regmap, pclk, SD clock plus four bulk clocks, and platform hooks in `struct meson_mx_sdhc_data`; per-SoC hooks customize init, PDMA setup, pre-send waits, and whether hardware auto-flushes all commands.
- Configuration behavior: command launch is built in `meson_mx_sdhc_start_cmd()`, which sets IRQ masks, pack length, total packs, PDMA address, and manual-stop mode for multi-block `CMD53`; tuning scans RX clock phase windows and selects the midpoint of the best valid range.
- Dependencies: regmap MMIO, CCF clocks exported by `meson-mx-sdhc-clkc.c`, regulators, DMA mapping, MMC core tuning/busy APIs, DT match data, and threaded IRQs.
- Integration role: probe initializes hardware, registers the internal clock controller, enables pclk, sets host limits/capabilities, and exposes normal MMC ops with execute-tuning support.
- Risks/study notes: all DMA use assumes a single SG entry’s DMA address is sufficient for the command path (`MESON_SDHC_ADDR` gets only `sg_dma_address(cmd->data->sg)`), so the exposed limits/usage pattern matter. Error recovery resets the controller on some command failures and always clears FIFOs after data transfers, mirroring vendor behavior rather than an obviously documented hardware requirement.

## `sources/bpf-next/drivers/mmc/host/meson-mx-sdhc.h`
- Purpose: shared register/bitfield definitions for the Meson MX SDHC clock helper and host driver.
- Important symbols: register offsets such as `MESON_SDHC_SEND`, `CTRL`, `STAT`, `CLKC`, `PDMA`, `ICTL`, `ISTA`, `SRST`, `ENHC`, and `CLK2`; bitfields describe command composition, bus width, DMA/PIO response readback, interrupts, resets, and RX/SD clock phases.
- Dependencies: only `linux/bitfield.h` plus users of the header; it also declares `meson_mx_sdhc_register_clkc()`.
- Integration role: this header is the stable local interface between `meson-mx-sdhc-clkc.c` and `meson-mx-sdhc-mmc.c`, and centralizes SoC register semantics.
- Risks/study notes: many driver behaviors are encoded through `FIELD_PREP/FIELD_GET` on these masks, so wrong mask widths would silently corrupt command and timing programming; `SEND_TOTAL_PACK` and `CTRL_PACK_LEN` especially shape maximum block count and sub-512-byte handling.

## `sources/bpf-next/drivers/mmc/host/meson-mx-sdio.c`
- Purpose: older Meson6/8/8b SDIO/MMC host driver for the multi-slot SDIO controller, currently registering only the first `mmc-slot` child node due to MMC core limitations.
- Important symbols: `struct meson_mx_mmc_host` tracks controller-side regmap/IRQ/timer plus one selected slot and active request state; command sequencing uses `meson_mx_mmc_start_cmd()`, hard IRQ `meson_mx_mmc_irq()`, and timer-based timeout recovery.
- Configuration behavior: command formatting is very protocol-specific, with response bit counts encoded directly into `SEND`; data packet sizing is placed in `EXT_DATA_RW_NUMBER_MASK`; a small local clock tree is registered using a fixed `/2` clock plus a divider clock sourced from `"clkin"`.
- Dependencies: regmap MMIO, common clock framework, OF child platform-device creation for `"mmc-slot"`, DMA mapping, timer API, MMC core, and GPIO-based card-detect/write-protect helpers.
- Integration role: the controller device owns shared registers/IRQ/clock, while a synthesized child platform device supplies the MMC slot node used for `devm_mmc_alloc_host()` and MMC property parsing.
- Risks/study notes: only the first `mmc-slot` child is supported, explicitly dropping additional slots. DMA mapping validates only the first SG entry’s alignment but then maps the whole list and programs only a single DMA base address, so practical use likely depends on the MMC layer presenting a single contiguous SG entry.

## `sources/bpf-next/drivers/mmc/host/mmc_hsq.c`
- Purpose: generic MMC host software queue (HSQ) implementation that layers a small tagged queue on top of standard or atomic host request callbacks and exposes it through the CQE-style MMC interface.
- Important symbols: `mmc_hsq_request()` enqueues by tag, `mmc_hsq_pump_requests()` dispatches the next request when the host is idle, `mmc_hsq_finalize_request()` completes the in-flight slot and wakes/pumps the queue, and `mmc_hsq_modify_threshold()` dynamically raises `mmc->hsq_depth` for certain 4 KiB write patterns.
- Configuration behavior: queue depth is normally 2 but is raised to 5 when two queued 4 KiB write requests are present; retry-on-`-EBUSY` from `request_atomic()` is offloaded to `retry_work` to avoid expensive atomic-context retries.
- Dependencies: MMC host/CQE core, workqueues, wait queues, and spinlocks; it relies on host drivers calling back into `mmc_hsq_finalize_request()` when a request really completes.
- Integration role: this file supplies `mmc_cqe_ops` for hosts that want software queueing without hardware CQE, bridging CQE-facing core code to ordinary host `request`/`post_req` implementations.
- Risks/study notes: correctness depends on precise ownership of `hsq->mrq`, `slot[tag].mrq`, and `tag_slot[]` under spinlock. Recovery mode (`recovery_halt`) blocks queueing and dispatch, so hosts must pair recovery start/finish correctly or the queue will stall.

## `sources/bpf-next/drivers/mmc/host/mmc_hsq.h`
- Purpose: public local header for the MMC software queue facility.
- Important symbols: queue sizing constants (`HSQ_NUM_SLOTS`, `HSQ_NORMAL_DEPTH`, `HSQ_PERFORMANCE_DEPTH`), `struct hsq_slot`, and `struct mmc_hsq` with queue bookkeeping, wait/retry state, and the tag-linked-list array `tag_slot[]`.
- Dependencies: MMC core types and kernel sync primitives via consumers; function prototypes expose init, suspend/resume, and finalize hooks.
- Integration role: host drivers or shared MMC infrastructure include this header to embed `struct mmc_hsq` and wire the software queue into an `mmc_host`.
- Risks/study notes: `HSQ_INVALID_TAG` is encoded as `HSQ_NUM_SLOTS`, so all tag handling assumes valid tags are strictly `< 64`; the layout shows this queue is single in-flight plus queued-followers, not true multi-dispatch hardware CQE.

## `sources/bpf-next/drivers/mmc/host/mmc_spi.c`
- Purpose: SPI transport implementation for SD/MMC cards, translating MMC requests into SPI command/response/data-token transactions while keeping chip select active across multi-message exchanges.
- Important symbols: `struct mmc_spi_host` bundles SPI messages/transfers, scratch space, all-ones TX buffer, and optional platform hooks; major protocol helpers are `mmc_spi_command_send()`, `mmc_spi_response_get()`, `mmc_spi_readblock()`, `mmc_spi_writeblock()`, and `mmc_spi_data_do()`.
- Configuration behavior: supports SPI-specific response types (`R1/R1B/R2/R3` via MMC SPI flags), CRC7/CRC16 handling, multiblock stop tokens, power sequencing, card-detect IRQ via platform glue, and clock/mode adjustments through `set_ios`.
- Dependencies: SPI core with full-duplex support, MMC core SPI response conventions, CRC helpers, scatterlist/page mapping, optional platform data (`mmc_spi_platform_data`) for power/card-detect, and GPIO-based CD/RO helpers.
- Integration role: this is a full `spi_driver` exposing an `mmc_host` on top of a raw SPI device; it serializes access with `spi_bus_lock()` because MMC-over-SPI requires chip-select continuity across multiple protocol phases.
- Risks/study notes: the driver contains numerous robustness hacks for non-compliant cards, including shifted responses/tokens, extra busy bytes, and CRC retry loops on data errors. It assumes the SPI bus segment is effectively dedicated because shared-bus CS policy is incompatible with this multi-message protocol style.
