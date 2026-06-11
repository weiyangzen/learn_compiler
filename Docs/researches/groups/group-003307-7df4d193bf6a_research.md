## `sources/bpf-next/drivers/spi/spi-nxp-xspi.c`
- Purpose: SPI-mem host driver for NXP xSPI, with dynamic LUT programming, IP-bus command execution, and optional AHB-mapped reads. It is structured around `spi_controller_mem_ops` rather than generic `transfer_one`.
- Important symbols/config: `struct nxp_xspi`, `struct nxp_xspi_devtype_data`, `XSPI_SEQID_LUT` (single reused LUT slot 15), `XSPI_QUIRK_USE_IP_ONLY`, `nxp_xspi_mem_ops`, `nxp_xspi_mem_caps` (`dtr`, `per_op_freq`, `swap16`), and the large register/LUT opcode map.
- Dependencies/integration: plugs into `spi-mem`; uses runtime PM, clocks, IRQ completion, device-tree match data (`nxp,imx94-xspi`), and per-op frequency changes. `nxp_xspi_exec_op()` chooses AHB reads when possible, otherwise falls back to IP-triggered transfers.
- Risks: `nxp_xspi_select_mem()` is `void` and silently returns on clock reconfiguration failures, so later transfer code can proceed with partially updated controller state. FIFO helpers cast to `u32 *` on arbitrary buffers, which can be alignment-sensitive. Dummy-cycle comment says max 32 cycles but the code enforces `> 64`. DTR support is effectively only full `8D-8D-8D`.
- Study notes: follow `supports_op()` -> `select_mem()` -> `prepare_lut()` -> `ahb_read()`/`do_op()` -> `sw_reset()`. The reset/DLL/DDR paths are the hardware bring-up core; the LUT builder is the key spi-mem translation layer.

## `sources/bpf-next/drivers/spi/spi-oc-tiny.c`
- Purpose: simple OpenCores “tiny SPI” master implemented on top of `spi_bitbang`, with optional interrupt-driven byte transfers and a polling fallback.
- Important symbols/config: `struct tiny_spi`, register offsets `TINY_SPI_*`, status bits `TINY_SPI_STATUS_TXE/TXR`, `tiny_spi_baud()`, `tiny_spi_txrx_bufs()`, and OF properties `clock-frequency` and `baud-width`.
- Dependencies/integration: integrates through `spi_bitbang`; uses platform resources, optional IRQ, platform data or OF config, and exposes mode bits `SPI_CPOL | SPI_CPHA | SPI_CS_HIGH`.
- Risks: polling helpers `tiny_spi_wait_txr()`/`tiny_spi_wait_txe()` busy-loop with no timeout. Only 8-bit byte-stream transfers are visible here. Interrupt and PIO paths have subtly different RX register usage (`TXDATA` during pipeline, `RXDATA` for last byte), so debugging should compare both paths carefully.
- Study notes: the whole driver centers on `tiny_spi_txrx_bufs()`. Start there, then compare `tiny_spi_irq()` to understand how the two-byte pipeline works.

## `sources/bpf-next/drivers/spi/spi-offload-trigger-adi-util-sigma-delta.c`
- Purpose: minimal SPI offload trigger provider for an ADI sigma-delta utility block; it only advertises a data-ready trigger source.
- Important symbols/config: `adi_util_sigma_delta_match()` matches `SPI_OFFLOAD_TRIGGER_DATA_READY` with zero arguments; `adi_util_sigma_delta_ops` only provides `.match`.
- Dependencies/integration: depends on the SPI offload trigger provider API in `linux/spi/offload/provider.h`; probe requires an enabled clock and registers the trigger with `devm_spi_offload_trigger_register()`.
- Risks: there is no validate/enable/disable/request/release path here, so all semantics beyond simple matching are delegated to consumers or the underlying hardware block. Probe hard-fails if the clock is unavailable.
- Study notes: this is mainly an adapter from firmware node presence to offload-trigger discovery.

## `sources/bpf-next/drivers/spi/spi-offload-trigger-pwm.c`
- Purpose: generic periodic SPI offload trigger implemented with a PWM waveform.
- Important symbols/config: private state `struct spi_offload_trigger_pwm_state`, match type `SPI_OFFLOAD_TRIGGER_PERIODIC`, `validate()` using `pwm_round_waveform_might_sleep()`, `enable()` using `pwm_set_waveform_might_sleep()`, and `disable()` by forcing duty cycle to zero.
- Dependencies/integration: hooks into the SPI offload trigger framework and Linux PWM subsystem. Probe gets a PWM, enables it with zero duty, then registers the trigger against the device fwnode.
- Risks: disable does not turn the PWM off, it keeps the PWM enabled with `duty_length_ns = 0`; that is intentional for “trigger off” semantics but matters for power/debug expectations. Current implementation fixes duty cycle at 50%, so only frequency/offset are variable.
- Study notes: `validate()` mutates requested config to hardware-rounded values, so consumers should re-check the resulting `frequency_hz` and `offset_ns`.

## `sources/bpf-next/drivers/spi/spi-offload.c`
- Purpose: shared SPI offload core that manages offload-provider objects, consumer acquisition, trigger discovery/registration, lifecycle, and optional DMA stream channel access.
- Important symbols/config: `devm_spi_offload_alloc()`, `devm_spi_offload_get()`, `devm_spi_offload_trigger_get()`, `spi_offload_trigger_validate()`, `spi_offload_trigger_enable()/disable()`, `devm_spi_offload_trigger_register()`, and internal `struct spi_offload_trigger` with `kref`, `fwnode`, `ops`, `priv`, and mutex.
- Dependencies/integration: ties SPI controllers exposing `get_offload/put_offload` to peripheral consumers; trigger lookup is firmware-based via `trigger-sources` and `#trigger-source-cells`. Uses devm actions heavily for cleanup and ref release.
- Risks: unmatched triggers return `-EPROBE_DEFER`, which is useful for provider/consumer ordering but can also mask a permanent mismatch. Unregistering a trigger nulls `ops`/`priv` under lock so stale references fail with `-ENODEV` rather than UAF; that is safe but can be surprising during teardown races.
- Study notes: the main flow is provider alloc/register -> consumer get -> trigger get by fwnode reference -> validate/enable/disable. The ordering in `spi_offload_trigger_enable()` is notable: offload-side `trigger_enable` runs before trigger-side `.enable`, with rollback on failure.

## `sources/bpf-next/drivers/spi/spi-omap-uwire.c`
- Purpose: legacy OMAP1 MicroWire master using `spi_bitbang` and direct register pokes into the uWire block.
- Important symbols/config: `struct uwire_spi`, per-device `struct uwire_state`, global `uwire_base`, CSR/SR register bit definitions, `uwire_chipselect()`, `uwire_txrx()`, and `uwire_setup_transfer()` clock-divider logic.
- Dependencies/integration: tied to old OMAP1 headers/muxing, fixed physical base `UWIRE_BASE_PHYS`, and a functional clock `fck`. Exposes half-duplex transfers with 1..16 bits-per-word.
- Risks: uses a global MMIO base instead of per-instance state, so it is not multi-instance friendly. Polling relies on `wait_uwire_csr_flag()` with long jiffy-based timeouts and printk on failure. Address/IRQ handling is explicitly marked FIXME and still uses hard-coded assumptions like `bus_num = 2`.
- Study notes: `uwire_txrx()` shows the protocol behavior best; `uwire_setup_transfer()` explains how OMAP-specific dividers and mode bits map to SPI core settings.

## `sources/bpf-next/drivers/spi/spi-omap2-mcspi.c`
- Purpose: full-featured OMAP2/OMAP4/AM654 McSPI controller driver supporting host and target mode, PIO and DMA transfers, per-chipselect context, runtime PM, and optional multi-channel mode.
- Important symbols/config: `struct omap2_mcspi`, `struct omap2_mcspi_cs`, `struct omap2_mcspi_dma`, `omap2_mcspi_transfer_one()`, `omap2_mcspi_prepare_message()`, FIFO control via `omap2_mcspi_set_fifo()`, and DT match configs carrying `regs_offset`/`max_xfer_len`.
- Dependencies/integration: standard SPI controller path (`transfer_one`, `prepare_message`, `can_dma`, `set_cs`, `target_abort`), Linux DMAEngine, runtime PM, pinctrl sleep/default states, DT properties like `ti,spi-num-cs`, `ti,pindir-d0-out-d1-in`, and `spi-slave`.
- Risks: transfer logic is complex and stateful, especially DMA RX length reduction, turbo mode handling, and FORCE-bit chip-select restoration across single vs multi mode. Multi-mode enablement is deliberately strict and message-wide; a single incompatible transfer disables it. Suspend/resume depends on shadow register state in linked `ctx.cs` entries.
- Study notes: the key execution chain is `prepare_message()` -> `setup_transfer()` -> `transfer_one()` -> PIO or DMA backend. For debugging, track `chconf0`, `chctrl0`, and runtime-PM boundaries together.

## `sources/bpf-next/drivers/spi/spi-orion.c`
- Purpose: Marvell Orion/Armada SPI master with per-transfer register programming, polling-based PIO transfers, and a limited “direct access” mapped-write fast path.
- Important symbols/config: `struct orion_spi_dev` SoC capability table, `orion_spi_baudrate_set()`, `orion_spi_mode_set()`, `orion_spi_write_read_8bit()/16bit()`, `orion_spi_set_cs()`, and optional child `direct_access` windows.
- Dependencies/integration: platform SPI controller with runtime PM and OF match data. Child DT nodes can get direct-mode mappings by resource index derived from chip select.
- Risks: all normal transfers are synchronous polling with `udelay(1)` loops up to 2000 iterations per word. Direct mode only handles TX, only 8-bit words, and is disabled when `SPI_CS_WORD` is used. `orion_spi_setup()` manually calls runtime suspend/resume helpers under `CONFIG_PM`, which is unusual compared with standard PM API usage.
- Study notes: separate SoC-specific baud logic for `ORION_SPI` vs `ARMADA_SPI` is the main hardware-specific part. The Armada 380 50 MHz CPOL=CPHA=1 erratum workaround is explicitly encoded and worth tracing.

## `sources/bpf-next/drivers/spi/spi-pci1xxxx.c`
- Purpose: Microchip PCI1xxxx SPI bus driver for one or two hardware SPI instances, with optional BAR2-backed DMA and MSI fan-out.
- Important symbols/config: `struct pci1xxxx_spi`, per-instance `struct pci1xxxx_spi_internal`, the large PCI/DMA register map, `pci1xxxx_spi_transfer_with_io()`, `pci1xxxx_spi_transfer_with_dma()`, `pci1xxxx_spi_dma_init()`, and suspend/resume config save via `store_restore_config()`.
- Dependencies/integration: PCI core, MSI/MSI-X vector allocation, SPI core `transfer_one`/`set_cs`/`can_dma`, DMA-mapped scatterlists, and a hardware syslock protecting shared system registers.
- Risks: DMA is only enabled on newer revisions (`dev_rev >= 0xC0`) and only when mapped to PF0; otherwise the driver silently falls back to PIO. DMA path requires TX SG data and does not support pure RX DMA. Probe allocates each controller with `devm_spi_alloc_host(dev, sizeof(struct spi_controller))` and then stores per-instance state separately with `spi_controller_set_devdata()`, which is unusual and worth double-checking. Suspend waits in a polling loop for in-flight transfers to finish.
- Study notes: the interrupt model splits into SPI completion plus DMA RD/WR completion vectors. The DMA flow is staged: DMA-to-command-buffer completion triggers GO, SPI completion schedules DMA-from-response-buffer and next SG chunk.

## `sources/bpf-next/drivers/spi/spi-pic32-sqi.c`
- Purpose: PIC32 SQI half-duplex controller driver using DMA buffer descriptors and a controller-owned BD engine rather than per-word PIO.
- Important symbols/config: `struct pic32_sqi`, hardware `struct buf_desc`, software `struct ring_desc`, `pic32_sqi_one_transfer()`, `pic32_sqi_one_message()`, `ring_desc_ring_alloc()`, and SQI config bits such as `PESQI_MODE_DMA`, lane selection, and BD control flags (`BD_DATA_RECV`, `BD_DUAL`, `BD_QUAD`, `BD_LAST`).
- Dependencies/integration: platform SPI controller with `transfer_one_message`, `prepare_transfer_hardware`, `unprepare_transfer_hardware`, DMA-coherent descriptor memory, enabled clocks (`reg_ck`, `spi_ck`), and a single IRQ for BD completion/error.
- Risks: the driver explicitly cannot honor per-transfer `speed_hz`, `bits_per_word`, or delays; it only switches on SPI-device changes. BD length handling uses `sg_dma_len()` directly even though `BD_BUFLEN`/`PESQI_BD_BUF_LEN_MAX` imply a per-descriptor size limit, so large SG segments deserve scrutiny. It is half-duplex only and assumes DMA for all transfers.
- Study notes: read the message path as “build BD chain from SGs -> mark final BD -> start BD processor -> wait for `PESQI_PKTCOMP`”. The ring allocator pre-chains all BD `next` pointers once at init.

## `sources/bpf-next/drivers/spi/spi-pic32.c`
- Purpose: PIC32 conventional SPI master supporting interrupt-driven PIO and optional DMAEngine-backed full-duplex transfers.
- Important symbols/config: `struct pic32_spi`, register block `struct pic32_spi_regs`, FIFO helpers generated by `BUILD_SPI_FIFO_RW`, `pic32_spi_prepare_message()`, `pic32_spi_one_transfer()`, `pic32_spi_dma_transfer()`, and DMA-prep flag `PIC32F_DMA_PREP`.
- Dependencies/integration: platform SPI controller, optional `spi-rx`/`spi-tx` DMA channels, three IRQs (`fault`, `rx`, `tx`), and GPIO-based chip select only. Host flags include `SPI_CONTROLLER_MUST_TX | SPI_CONTROLLER_MUST_RX`.
- Risks: setup rejects devices without a GPIO CS because hardware-managed `/CS` is considered unreliable with FIFO-driven transfers. DMA is optional, but `one_transfer()` decides between DMA and PIO by checking SG presence rather than calling `can_dma()` directly, so the core’s mapping behavior matters. The driver assumes simultaneous TX and RX and sets MUST_TX/MUST_RX; consumers relying on native half-duplex semantics should verify how the core supplies dummy buffers.
- Study notes: the main split is PIO IRQ pipeline vs DMA submission. `pic32_spi_set_word_size()` is the central place where FIFO handlers, register width, and DMA bus width stay aligned.
