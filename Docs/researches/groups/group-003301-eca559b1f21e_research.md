## `sources/bpf-next/drivers/spi/spi-axiado.c`
- Purpose: Linux SPI host driver for the Axiado AX3000 controller, with both normal `spi_controller` transfers and `spi-mem` direct ops. It is platform/DT-driven and manages clocks plus runtime PM.
- Key symbols: `ax_spi_init_hw()` programs CR1/CR2/CR3/SCDR/interrupt registers; `ax_transfer_one()` drives FIFO-based async transfers; `ax_spi_irq()` completes TX/RX using `AX_SPI_IVR_MTCV` and `AX_SPI_IVR_RFFV`; `ax_spi_mem_exec_op()` implements a polling-style `spi-mem` path; `ax_spi_mem_adjust_op_size()` limits mem payload by FIFO minus protocol overhead.
- State model: `struct ax_spi` tracks MMIO base, clocks, FIFO depth, current transfer buffers/counters, and two separate RX word-unpacking states, one for `spi-mem` polling and one for IRQ-driven controller transfers.
- Dependencies/integration: uses Linux SPI core, `spi-mem`, platform resources, IRQs, clocks, DT `num-cs`, and runtime PM. Probe wires `prepare_message`, `transfer_one`, `set_cs`, PM hooks, and `mem_ops`.
- Risks: `ax_spi_chipselect()` ignores `is_high` and only rewrites the target-select bits, so assert/deassert semantics are not explicit. `ax_spi_config_clock_mode()` ends by unconditionally writing `0x03` to `AX_SPI_CR1`, which appears to override the CPOL/CPHA computation. `ax_spi_process_rx_and_finalize()` only decrements `avail_bytes` when a new 32-bit word is first fetched, so newly staged bytes can remain buffered and not fully drained in the same call.
- Study notes: the driver assumes an 8-bit logical stream on top of a 32-bit RX FIFO. The IRQ path is designed around “discard vs copy” accounting, and the `spi-mem` path is separate enough that bugs may not reproduce across both APIs.

## `sources/bpf-next/drivers/spi/spi-axiado.h`
- Purpose: register map, bit definitions, constants, and the controller-private `struct ax_spi` for the Axiado driver.
- Important configuration: fixed `FIFO_DEPTH` of 256 bytes, default divider `AX_SPI_SCD_DEFAULT`, `AX_SPI_DEFAULT_NUM_CS = 4`, command buffer size `16`, RX drain limit `24`, transfer timeout `1000`, autosuspend `3000 ms`.
- Key fields in `struct ax_spi`: MMIO/clocks, cached clock rate and speed, TX/RX buffer pointers and counts, detected FIFO depth, two RX word-unpack buffers (`*_for_irq` and normal), plus `rx_discard`/`rx_copy_remaining`.
- Dependencies/integration: consumed entirely by `spi-axiado.c`; the register bits mirror the IP block interface and effectively define the ABI between driver logic and hardware.
- Risks: several comments and names suggest hand-maintained definitions with typos (`TRESHOLD`, `Enabel`) and the FIFO depth is hard-coded even though the `.c` code presents it as “detected”. Target-select encodings are compact and easy to misuse if CR2 layout changes.
- Study notes: this header makes clear the driver only targets 8-bit words and host mode, and that RX FIFO handling is central enough to deserve dedicated state in the private struct.

## `sources/bpf-next/drivers/spi/spi-bcm-qspi.c`
- Purpose: common Broadcom QSPI driver supporting two hardware paths: MSPI for generic command transfers and BSPI for accelerated flash reads. It is intended for reuse by SoC wrapper drivers.
- Key symbols: `struct bcm_qspi` carries controller state, MSPI/BSPI mode, completions, endian mode, rev info, and current transfer positions. `bcm_qspi_exec_mem_op()` selects BSPI vs MSPI for `spi-mem` reads. `bcm_qspi_transfer_one()` handles standard SPI transfers through MSPI. `bcm_qspi_probe()` sets resources, IRQs, clocking, and registers the controller.
- BSPI path: `bcm_qspi_bspi_set_mode()` configures flex or strap-override mode for single/dual/quad reads; `bcm_qspi_bspi_exec_mem_op()` breaks reads into `BSPI_READ_LENGTH` chunks and completes them via RAF interrupts; alignment and boundary checks force fallbacks to MSPI.
- MSPI path: `write_to_hw()` fills TXRAM/CDRAM slots, `read_from_hw()` drains RXRAM with 8/16/32/64-bit handling, and `update_qspi_trans_byte_count()` decides when to stop, deselect, or delay. Clock programming is centralized in `bcm_qspi_hw_set_parms()`.
- Dependencies/integration: SPI core, `spi-mem`, DT-compatible matching data, optional SoC interrupt-controller callbacks from `spi-bcm-qspi.h`, optional separate chip-select register, optional big-endian MMIO.
- Risks: suspend/resume ordering is suspicious because `bcm_qspi_resume()` calls `bcm_qspi_hw_init()` before `clk_prepare_enable()`. The `spi-mem` implementation only supports read-like ops with address/data-in; unsupported ops return `-EOPNOTSUPP`. Control flow is highly split between BSPI/MSPI, making feature parity and bug reproduction path-dependent.
- Study notes: this file is effectively a shared core, with SoC wrappers mainly supplying compatible matching and optional interrupt-controller plumbing. BSPI is optimized for flash reads, not as a general replacement for MSPI.

## `sources/bpf-next/drivers/spi/spi-bcm-qspi.h`
- Purpose: shared definitions for the Broadcom QSPI core and its SoC wrappers.
- Important symbols: interrupt masks for BSPI/MSPI/L1 muxing, `enum { MSPI_DONE, BSPI_DONE, BSPI_ERR, MSPI_BSPI_DONE }`, `struct bcm_qspi_soc_intc` callback table, and endian-aware `bcm_qspi_readl()` / `bcm_qspi_writel()`.
- Integration role: provides the hardware/SoC interrupt abstraction used by `bcm_qspi_probe()` and the wrapper drivers, plus exported probe/remove/PM declarations.
- Dependencies: Linux MMIO helpers, platform device declarations, and `bool`/`u32` types.
- Risks: `get_qspi_mask()` is a small policy table that wrappers may rely on; unsupported `type` values silently map to `0`. The header is thin, so most behavior contracts live implicitly in the `.c` implementation.
- Study notes: the important boundary here is “common controller core vs SoC-specific interrupt fan-in logic”; wrappers mostly pass or implement a `bcm_qspi_soc_intc`.

## `sources/bpf-next/drivers/spi/spi-bcm2835.c`
- Purpose: full-featured Broadcom BCM2835 SPI controller driver with polling, IRQ, and DMA paths, plus GPIO-backed CS handling and debugfs counters.
- Key symbols: `struct bcm2835_spi` tracks active transfer state, DMA descriptors, prologue bookkeeping, and usage counters; `bcm2835_spi_transfer_one()` chooses polling/IRQ/DMA based on transfer size and DMA availability; `bcm2835_spi_prepare_message()` preloads per-target CS mode; `bcm2835_dma_init()` sets up cyclic descriptors for RX-only/TX-only corner cases.
- Hardware strategy: polling for short transfers, IRQ for medium transfers, DMA for large transfers. The DMA path includes a “prologue” workaround (`bcm2835_spi_transfer_prologue()`) to handle SG entries whose first segment is not 4-byte aligned for FIFO/DMA width constraints.
- Dependencies/integration: SPI core, DMA engine, DT register address extraction for DMA slave config, GPIO descriptors, platform clock/IRQ, debugfs. The driver registers `handle_err`, `max_transfer_size`, and can dynamically fall back if DMA setup fails.
- Risks: a lot of behavior is driven by hardware errata/workarounds, including writable `DONE`, garbled FIFO contents when toggling DMA mode, and RX-only DMA overfilling TX FIFO after completion. Native CS support is partially replaced with a GPIO lookup hack, which is explicitly described as a compatibility workaround.
- Study notes: the most instructive parts are the DMA prologue/undo logic and the split completion model: RX DMA callback completes bidirectional/RX-only transfers, TX DMA callback completes TX-only transfers after actively draining RX side effects.

## `sources/bpf-next/drivers/spi/spi-bcm2835aux.c`
- Purpose: driver for the BCM2835 auxiliary SPI block, using a simpler FIFO model and only polling/IRQ transfer modes.
- Key symbols: `struct bcm2835aux_spi` holds register base, clock/IRQ, cached CNTL register values, transfer pointers/counts, pending byte count, and debugfs counters. `bcm2835aux_spi_transfer_one()` computes clock divisor and chooses polling vs IRQ. `bcm2835aux_spi_transfer_helper()` is the shared FIFO read/write engine.
- Transfer model: the controller uses variable-width FIFO writes of up to 3 bytes at a time via `BCM2835_AUX_SPI_IO`/`TXHOLD`, with `pending` tracking outstanding bytes not yet read back. `prepare_message()` precomputes polarity/sample configuration, and `unprepare_message()` hard-resets the block.
- Dependencies/integration: SPI core, platform clock/IRQ, DT match, debugfs. The driver advertises GPIO-descriptor CS support and only exposes one native CS for legacy DT fallback.
- Risks: native chip select is explicitly unreliable and unsupported beyond CS0. The driver does not advertise `SPI_CPHA`, and its mode handling is limited compared with the main BCM2835 driver. No DMA path exists, so long transfers are interrupt-driven only.
- Study notes: compared with `spi-bcm2835.c`, this is the leaner sibling: simpler hardware programming, smaller FIFO chunks, fewer features, and stronger assumptions about CS handling via GPIO.

## `sources/bpf-next/drivers/spi/spi-bcm63xx-hsspi.c`
- Purpose: Broadcom BCM63xx high-speed SPI driver centered on whole-message execution, with an optimization to merge eligible transfer sequences using the controller’s prepend feature.
- Key symbols: `struct bcm63xx_hsspi` stores mutexes, completion, MMIO/fifo pointers, clock state, runtime-configurable `wait_mode` and `xfer_mode`, plus prepend staging state. Sysfs attributes `wait_mode` and `xfer_mode` expose policy knobs.
- Transfer modes: `bcm63xx_prepare_prepend_transfer()` checks if a message can be compressed into a single hardware transaction; `bcm63xx_hsspi_do_prepend_txrx()` executes that fast path. Otherwise `bcm63xx_hsspi_do_dummy_cs_txrx()` uses a dummy-CS polarity hack to keep the real CS effectively asserted across multiple transfers.
- Dependencies/integration: SPI core with `transfer_one_message`, `spi-mem` support only through `.supports_op`, DT `num-cs`, optional reset and PLL clock, runtime PM, sysfs group, completion IRQ or polling wait.
- Risks: the dummy-CS workaround picks `dummy_cs = !spi_get_chipselect(spi, 0)`, which only clearly alternates between CS0 and CS1 despite the driver advertising up to 8 chip selects. Prepend mode supports only narrow message shapes and is bounded by FIFO size, prepend count, and multi-bit start offset limits. User-selected prepend mode can turn otherwise recoverable cases into hard `-EINVAL`.
- Study notes: this file is valuable for understanding Linux SPI message coalescing at the controller-driver level. The driver avoids `transfer_one()` and instead owns message sequencing itself.

## `sources/bpf-next/drivers/spi/spi-bcm63xx.c`
- Purpose: legacy Broadcom BCM63xx SPI controller driver for older 6348/6358-style cores, using a small register-map abstraction to support two hardware layouts.
- Key symbols: `struct bcm63xx_spi` stores register offsets, FIFO size, MMIO pointers, IRQ/completion, and clock. `bcm63xx_spi_transfer_one()` merges transfers opportunistically because the hardware cannot keep CS asserted between independent transfers. `bcm63xx_txrx_bufs()` writes the staged FIFO, issues the command, waits for IRQ completion, and copies RX data back out.
- Configuration model: per-SoC `reg_offsets[]` tables define the hardware ABI. `bcm63xx_spi_setup_transfer()` maps requested `speed_hz` to a discrete clock table and updates `SPI_CLK_CFG`.
- Dependencies/integration: SPI core with `transfer_one_message`, platform or OF matching, shared reset controller, runtime PM, IRQ completion. Supports only `SPI_CPOL | SPI_CPHA` and 8-bit words.
- Risks: merged transfers must share speed and cannot include delays; FIFO size is a hard ceiling. Read-only transfers need dummy bytes written because of a visible hardware “hidden accumulator” behavior. Prepend optimization is narrow: only one small leading TX transfer can be prepended.
- Study notes: this is a simpler predecessor to the HSSPI driver. The key design pattern is “message-level software composition to fake missing hardware CS semantics.”

## `sources/bpf-next/drivers/spi/spi-bcmbca-hsspi.c`
- Purpose: BCMBCA-specific high-speed SPI driver derived from the BCM63xx HSSPI family, but using an external `spim-ctrl` register block for chip-select override instead of the older dummy-CS/prepend machinery.
- Key symbols: `struct bcmbca_hsspi` keeps mutexes, completion, MMIO bases for both HSSPI and `spim_ctrl`, clocks, FIFO pointer, and polling/IRQ wait mode. `bcmbca_hsspi_set_cs()` drives override bits in `spim_ctrl`. `bcmbca_hsspi_transfer_one()` walks the SPI message and manually preserves or toggles CS between transfers.
- Transfer model: `bcmbca_hsspi_do_txrx()` chunks transfers through the 512-byte FIFO, supports single or dual I/O, and explicitly asserts CS just before starting the first chunk. The controller is used in message mode via `transfer_one_message`.
- Dependencies/integration: SPI core, DT resources `"hsspi"` and `"spim-ctrl"`, clocks/optional PLL fallback, runtime PM, sysfs `wait_mode`, shared IRQ completion.
- Risks: special-casing `cs == 7` skips CS override entirely for an internal voice use case, so behavior is not uniform across all chip selects. There is no prepend optimization or `spi-mem` hook, so flash-oriented workloads rely on generic SPI message execution. `bcmbca_hsspi_wait_cmd()` accepts a `cs` parameter but does not use it.
- Study notes: compared with `spi-bcm63xx-hsspi.c`, this variant trades prepend/dummy-CS complexity for an explicit out-of-band CS control register, making multi-transfer message handling easier to follow.

## `sources/bpf-next/drivers/spi/spi-bitbang-txrx.h`
- Purpose: inline bit-level transmit/receive templates for software SPI masters or “shift-register-like” hardware drivers.
- Key symbols: four helpers cover big-endian vs little-endian bit order and CPHA0 vs CPHA1 timing: `bitbang_txrx_be_cpha0()`, `bitbang_txrx_be_cpha1()`, `bitbang_txrx_le_cpha0()`, `bitbang_txrx_le_cpha1()`.
- Dependencies/integration: expects the including driver to define `setsck()`, `setmosi()`, `getmiso()`, and `spidelay()`. Honors `SPI_CONTROLLER_NO_TX` / `SPI_CONTROLLER_NO_RX` flags for 3-wire or half-duplex behavior.
- Risks: correctness depends entirely on caller-supplied GPIO/MMIO primitives and timing delay quality. `getmiso()` must return only `0` or `1`; any other value corrupts words. There is no runtime validation of electrical timing or word length beyond the caller’s inputs.
- Study notes: the `oldbit` optimization avoids redundant MOSI writes, and the helpers operate on a logical word register rather than bytes, making them reusable in multiple glue drivers.

## `sources/bpf-next/drivers/spi/spi-bitbang.c`
- Purpose: shared SPI bitbang framework that turns per-word or per-transfer software I/O primitives into a registered `spi_controller`.
- Key symbols: `struct spi_bitbang_cs` stores per-device timing and function pointers. `spi_bitbang_setup_transfer()` derives half-period nanoseconds and selects 8/16/32-bit buffer walkers. `spi_bitbang_init()` wires controller callbacks. `spi_bitbang_start()` registers the controller and `spi_bitbang_stop()` unregisters it.
- Data path: if a driver does not provide `txrx_bufs`, the framework uses `spi_bitbang_bufs()` plus the default word walkers `bitbang_txrx_8/16/32`. `spi_bitbang_transfer_one()` optionally runs `setup_transfer()`, invokes the buffer routine, converts partial positive counts into `-EREMOTEIO`, and finalizes the transfer.
- Dependencies/integration: SPI core, `spi_bitbang` structures from `linux/spi/spi_bitbang.h`, optional GPIO-descriptor CS handling, and driver-provided `chipselect`, `txrx_word[]`, `set_line_direction`, or `set_mosi_idle`.
- Risks: the `busy` flag is only tracked under a mutex and is not itself a scheduler or queueing mechanism. Very low target clocks can overflow the delay bound and cause `-EINVAL`. Custom CS handling is subtle because the framework must coexist with SPI core GPIO-CS behavior.
- Study notes: this file is the canonical bridge between tiny software SPI engines and the full Linux SPI controller API. It is especially useful for understanding how default controller methods are synthesized from smaller primitives.

## `sources/bpf-next/drivers/spi/spi-brcmstb-qspi.c`
- Purpose: minimal SoC wrapper that binds Broadcom STB/MSPI/QSPI compatibles to the shared `bcm_qspi` core.
- Key symbols: `brcmstb_qspi_probe()` just calls `bcm_qspi_probe(pdev, NULL)`; `brcmstb_qspi_remove()` delegates to `bcm_qspi_remove()`. PM comes directly from exported `bcm_qspi_pm_ops`.
- Dependencies/integration: DT compatibles `"brcm,spi-brcmstb-qspi"` and `"brcm,spi-brcmstb-mspi"`, plus the common code in `spi-bcm-qspi.[ch]`.
- Risks: all behavior lives in the shared core, so wrapper-level debugging must usually jump immediately into `bcm_qspi_probe()` and the common IRQ/mem-op paths.
- Study notes: this file exists mainly to turn a reusable controller library into a loadable platform driver for one SoC family.

## `sources/bpf-next/drivers/spi/spi-butterfly.c`
- Purpose: parport-based SPI bitbang adapter for the AVR Butterfly board, exposing an SPI bus over a custom parallel-port cable and auto-registering a DataFlash device.
- Key symbols: `struct butterfly` embeds `struct spi_bitbang`, parport state, cached output byte, and prebuilt `spi_board_info`. `setsck()`, `setmosi()`, `getmiso()`, and `butterfly_chipselect()` provide the glue required by `spi-bitbang-txrx.h`. `butterfly_txrx_word_mode0()` selects SPI mode 0 via `bitbang_txrx_be_cpha0()`.
- Integration role: `butterfly_attach()` claims the parport, powers/resets the board, starts the bitbang SPI controller, and creates an `mtd_dataflash` child device with hard-coded partitioning. `butterfly_detach()` unregisters everything and powers the board down.
- Dependencies/integration: parport subsystem, SPI bitbang framework, SPI flash/DataFlash support, MTD partitions, and a physical board/cable convention documented outside this file.
- Risks: the driver uses a global singleton `butterfly`, so only one adapter is supported. It assumes the hardware is present and does not probe selectively. Bus number `42`, partitions, and flash registration are hard-coded, making it tightly tailored to one setup.
- Study notes: this is a classic example of a small glue driver built on `spi_bitbang`: almost all controller logic is expressed as pin toggles plus a board-specific attach/detach sequence.
