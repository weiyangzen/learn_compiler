## `sources/bpf-next/drivers/media/pci/netup_unidvb/netup_unidvb_ci.c`
- Purpose: implements EN50221 CAM/CI support for the NetUP Universal Dual DVB-CI card, including slot reset, slot status polling, attribute/control-space access, interrupt acknowledge, and per-slot registration.
- Important symbols/config: CAM BAR1 offsets (`CAM0_*`, `CAM1_*`), shared control/status registers (`CAM_CTRLSTAT_READ_SET`, `CAM_CTRLSTAT_CLR`), CAM bit flags (`BIT_CAM_*`), and `CAM1_SHIFT` for slot 1 bit placement. `netup_unidvb_ci_register()` wires `struct dvb_ca_en50221` callbacks into `dev->ci[num]`.
- Dependencies/integration: depends on `netup_unidvb.h`, device MMIO windows (`bmmio0`, `bmmio1`), DVB CA core (`dvb_ca_en50221_*`), and the top-level ISR in `netup_unidvb_core.c`, which dispatches `NETUP_UNIDVB_IRQ_CI` to `netup_ci_interrupt()`.
- Risks/study notes: reset retries up to 3 times but still returns `0` even after timeout, so callers do not get a hard failure; slot APIs accept only `slot == 0` because each `dvb_ca_en50221` instance represents one physical slot; direct `u8 __force *` MMIO dereferences assume the BAR mapping is correct and ordered.

## `sources/bpf-next/drivers/media/pci/netup_unidvb/netup_unidvb_core.c`
- Purpose: main PCI driver for NetUP Universal Dual DVB-CI; owns PCI/MMIO/DMA setup, IRQ demux, frontend attachment, vb2 queue integration, CI/I2C/SPI initialization, and teardown.
- Important symbols/config: module param `spi_enable`; GPIO/DMA register map and bit definitions; `struct netup_dma_regs`; frontend configs for `cxd2841er`, `horus3a`, `ascot2e`, `helene`, `lnbh25`; vb2 ops (`dvb_qops`); DMA worker path (`netup_dma_interrupt()`, `netup_unidvb_ring_copy()`, `netup_unidvb_dma_worker()`).
- Dependencies/integration: depends on `netup_unidvb.h`, DVB/vb2 helpers, external frontend/tuner/LNB drivers, internal `netup_i2c_*`, `netup_spi_*`, and CI helpers. `netup_unidvb_initdev()` is the probe path; `module_pci_driver()` exposes PCI IDs for hw rev 1.3/1.4.
- Risks/study notes: interrupt dispatch is serialized with `else if`, so one ISR run handles only one reported source; `fe_name` is stack storage assigned to `fes[i]->dvb.name`, which looks lifetime-unsafe unless copied internally elsewhere; probe error unwinding is substantial and worth tracing carefully, especially around old firmware mode and optional SPI setup.

## `sources/bpf-next/drivers/media/pci/netup_unidvb/netup_unidvb_i2c.c`
- Purpose: custom interrupt-driven I2C master for the NetUP board’s internal buses, exposing two Linux `i2c_adapter`s backed by MMIO FIFOs and waitqueue-driven transfer completion.
- Important symbols/config: bus base offsets (`NETUP_I2C_BUS0_ADDR`, `NETUP_I2C_BUS1_ADDR`), timeout `NETUP_I2C_TIMEOUT`, TWI/FIFO bitfields, packed register layouts (`netup_i2c_fifo_regs`, `netup_i2c_regs`), state machine transitions in `netup_i2c_interrupt()` and `netup_i2c_xfer()`.
- Dependencies/integration: uses `netup_unidvb.h` for `struct netup_i2c` state and enum values, ties into the shared PCI ISR through `netup_i2c_interrupt()`, and is registered by `netup_i2c_register()` during core probe before frontend attach.
- Risks/study notes: only the interrupt path advances the state machine, so lost IRQs become transfer timeouts; `netup_i2c_xfer()` only handles the implemented synchronous patterns, not advanced I2C features; reset is aggressive and silently used when state is not `STATE_DONE`.

## `sources/bpf-next/drivers/media/pci/netup_unidvb/netup_unidvb_spi.c`
- Purpose: exposes the board’s internal SPI engine as a Linux `spi_controller`, primarily to access onboard flash through an `m25p128` device/MTD partition.
- Important symbols/config: SPI control bits (`NETUP_SPI_CTRL_*`), `NETUP_SPI_TIMEOUT`, packed `netup_spi_regs`, static flash partition description (`netup_spi_flash_partitions`, `spi_flash_data`, `netup_spi_board`), and fragmenting transfer loop in `netup_spi_transfer()`.
- Dependencies/integration: depends on `netup_unidvb.h`, Linux SPI/MTD APIs, and core ISR dispatch via `netup_spi_interrupt()`. `netup_spi_init()` allocates/registers the controller and then creates a child SPI flash device.
- Risks/study notes: transfer wait uses `wait_event_timeout()` but maps all non-`SPI_STATE_DONE` outcomes to `-EIO`; the partition uses `MTD_CAP_ROM`, implying read-only exposure; `netup_spi_name` is global mutable storage reused for the partition name.

## `sources/bpf-next/drivers/media/pci/ngene/Kconfig`
- Purpose: Kconfig entry for the Micronas nGene PCIe DVB bridge driver.
- Important symbols/config: `CONFIG_DVB_NGENE` is tristate, depends on `DVB_CORE && PCI && I2C`, and auto-selects a large set of frontend/tuner/LNB/CI helper drivers when `MEDIA_SUBDRV_AUTOSELECT` is enabled.
- Dependencies/integration: the selected symbols match the attachment logic in `ngene-cards.c` and the CI path using `cxd2099`.
- Risks/study notes: autoselection breadth reflects how many board variants are multiplexed behind one bridge driver; missing a selected subdriver would break probe-time attach paths.

## `sources/bpf-next/drivers/media/pci/ngene/Makefile`
- Purpose: build description for the nGene driver.
- Important symbols/config: aggregates `ngene-core.o ngene-i2c.o ngene-cards.o ngene-dvb.o` into `ngene.o`, gated by `CONFIG_DVB_NGENE`.
- Dependencies/integration: adds include paths for shared frontend and tuner headers, matching the heavy direct inclusion in `ngene-cards.c`.
- Risks/study notes: the single module layout means probe/runtime logic, card tables, I2C transport, and DVB helpers are tightly linked and not independently selectable.

## `sources/bpf-next/drivers/media/pci/ngene/ngene-cards.c`
- Purpose: card database plus demod/tuner probing/attachment logic for many nGene-based products, including DuoFlex/XO2 variants, EEPROM helpers, and PCI ID matching.
- Important symbols/config: generic I2C helper wrappers, attachment helpers (`demod_attach_*`, `tuner_attach_*`), module detection (`port_has_*`, `port_has_xo2()`), EEPROM tag accessors, `osc_deviation()`, many static frontend/tuner configs, and `ngene_info_*` board descriptors used in `ngene_id_tbl`.
- Dependencies/integration: depends on `ngene.h`, many frontend/tuner headers, `dvb_attach()`/`dvb_module_probe()`, and `ngene_probe()` in `ngene-core.c`, which consumes `driver_data` as `struct ngene_info *`.
- Risks/study notes: probe logic is heuristic and hardware-specific, with fallbacks on alternate I2C addresses and repeated “ping twice” workarounds; several helpers return generic `-ENODEV` on attach failure, so root-cause visibility is limited; EEPROM parsing trusts tag walk structure and is worth reviewing for malformed contents.

## `sources/bpf-next/drivers/media/pci/ngene/ngene-core.c`
- Purpose: core nGene bridge implementation covering interrupts, firmware command transport, stream control, DMA/ring-buffer allocation, PCI startup/shutdown, and DVB channel lifecycle.
- Important symbols/config: module params `one_adapter`, `shutdown_workaround`, `debug`; MMIO helper macros; work handlers `event_bh_work` and `demux_bh_work`; firmware command path (`ngene_command*`); stream setup tables (`TSFeatureDecoderSetup`, `I2SConfiguration`, `ITUDecoderSetup`); buffer allocators (`AllocCommonBuffers()`, `AllocateRingBuffers()`); probe/remove hooks.
- Dependencies/integration: central hub for `ngene.h` structures, `ngene_i2c_init()`, DVB helpers in `ngene-dvb.c`, board metadata in `ngene-cards.c`, and optional CI attachment through `cxd_attach()`.
- Risks/study notes: command completion relies on shared-memory doorbells plus IRQ wakeups, so firmware/interrupt mismatches are high-impact; buffer ownership and state transitions (`State`, `HWState`, `nextBuffer`) are concurrency-sensitive; several failure paths intentionally continue or downgrade errors, especially in firmware/MSI handling.

## `sources/bpf-next/drivers/media/pci/ngene/ngene-dvb.c`
- Purpose: DVB-facing helpers for nGene TS input/output, CI device file operations, SW demux init, and CI-related TS offset repair.
- Important symbols/config: module param `ci_tsfix`; CI device fops (`ts_read`, `ts_write`, `ts_poll`); TS helpers `swap_buffer()`, `tsin_find_offset()`, `tsin_exchange()`, `tsout_exchange()`; feed control (`ngene_start_feed()`, `ngene_stop_feed()`).
- Dependencies/integration: used by `ngene-core.c` via `set_transfer()` and demux registration; `ngene_dvbdev_ci` is registered for CI-capable channels; ringbuffer access depends on `struct ngene` fields defined in `ngene.h`.
- Risks/study notes: `tsin_exchange()` contains nontrivial repair logic for CI-induced packet misalignment on channel 2 only; if `ci_tsfix` is disabled, malformed packet boundaries are just stripped by filler detection; flow control is ringbuffer-based and can silently drop data when free space is insufficient.

## `sources/bpf-next/drivers/media/pci/ngene/ngene-i2c.c`
- Purpose: implements the nGene firmware-mediated I2C master adapter API.
- Important symbols/config: command wrappers `ngene_command_i2c_read()` and `ngene_command_i2c_write()`, optional bus muxing via GPIO in `ngene_i2c_set_bus()`, `ngene_i2c_master_xfer()`, and `ngene_i2c_algo`.
- Dependencies/integration: depends on `ngene_command()` and `ngene_command_gpio_set()` from `ngene-core.c`; per-channel adapters are created by `ngene_i2c_init()` and then used heavily by `ngene-cards.c`.
- Risks/study notes: supported transaction patterns are narrow: write, read, or write-then-read; anything else returns `-EIO`; correctness depends on firmware command semantics rather than direct bus control, so debugging physical-bus issues requires following both driver and firmware protocol.

## `sources/bpf-next/drivers/media/pci/ngene/ngene.h`
- Purpose: shared ABI/header for the nGene driver family, defining MMIO addresses, firmware command formats, DMA/ring-buffer layouts, stream flags, device/channel structures, and exported cross-file prototypes.
- Important symbols/config: command opcodes (`enum OPCODES`), shared-memory offsets (`HOST_TO_NGENE`, `NGENE_EVENT`, etc.), packed firmware structs, buffer sizes/ring constants, `struct ngene`, `struct ngene_channel`, `struct ngene_info`, and IO mode/type enums.
- Dependencies/integration: included by all nGene source files and directly includes `cxd2099.h`, DVB/media headers, I2C, DMA, and workqueue types.
- Risks/study notes: many structures are hardware/firmware ABI and marked packed; field names like `Mode` vs `mode` and `State` vs `HWState` are easy to confuse; this header is the best starting point for understanding channel/buffer ownership across the subsystem.

## `sources/bpf-next/drivers/media/pci/pluto2/Kconfig`
- Purpose: Kconfig entry for the Pluto2 DVB-T PCI card driver.
- Important symbols/config: `CONFIG_DVB_PLUTO2` depends on `DVB_CORE && PCI && I2C`, selects `I2C_ALGOBIT` and `DVB_TDA1004X`.
- Dependencies/integration: matches `pluto2.c`, which bit-bangs I2C and attaches a `tda10046`.
- Risks/study notes: the help text makes explicit that transport data, not decoded video, is delivered over PCI.

## `sources/bpf-next/drivers/media/pci/pluto2/Makefile`
- Purpose: build description for the Pluto2 driver.
- Important symbols/config: builds single-object module `pluto2.o` under `CONFIG_DVB_PLUTO2`.
- Dependencies/integration: adds the DVB frontend include path for direct `tda1004x.h` use.
- Risks/study notes: simple one-file driver, so nearly all behavior is concentrated in `pluto2.c`.

## `sources/bpf-next/drivers/media/pci/pluto2/pluto2.c`
- Purpose: full Pluto2 PCI DVB-T driver: MMIO register programming, DMA handling, bit-banged I2C, frontend/tuner setup, DVB demux registration, and PCI probe/remove.
- Important symbols/config: register map (`REG_*`, `TSCR_*`, `SLCS_*`, PID filter bits), `struct pluto`, DMA constants (`TS_DMA_PACKETS`, `TS_DMA_BYTES`), I2C GPIO helpers, feed management (`pluto_start_feed()`/`pluto_stop_feed()`), DMA completion path `pluto_dma_end()`, frontend attach using `tda10046_attach()`, and tuner callback `lg_tdtpe001p_tuner_set_params()`.
- Dependencies/integration: depends on DVB core/demux/net, `i2c-algo-bit`, and `tda1004x`. PCI probe sets up IRQs, DMA mapping, I2C bus, DVB adapter, demux frontends, and the frontend.
- Risks/study notes: the DMA path carries several explicit hardware workarounds for bogus packet counts and interrupt storms; `pluto_hw_init()` ignores the return of `pluto_dma_map()`; PID hardware filtering is limited to 8 filters plus a full-TS fallback.

## `sources/bpf-next/drivers/media/pci/pt1/Kconfig`
- Purpose: Kconfig entry for Earthsoft PT1/PT2 support.
- Important symbols/config: `CONFIG_DVB_PT1` depends on `DVB_CORE && PCI && I2C`, and auto-selects `DVB_TC90522`, `DVB_PLL`, and `MEDIA_TUNER_QM1D1B0004`.
- Dependencies/integration: matches `pt1.c`, which probes TC90522 demods and satellite/terrestrial tuner variants.
- Risks/study notes: the selected set reflects mixed satellite and terrestrial frontend composition within one card family.

## `sources/bpf-next/drivers/media/pci/pt1/Makefile`
- Purpose: build description for the PT1/PT2 driver.
- Important symbols/config: produces module `earth-pt1.o` from `pt1.o`.
- Dependencies/integration: adds frontend and tuner include paths used directly by the source.
- Risks/study notes: single-source module again concentrates most complexity in one file.

## `sources/bpf-next/drivers/media/pci/pt1/pt1.c`
- Purpose: complete PT1/PT2 PCI driver implementing register programming, custom DMA table/buffer scheme, custom I2C sequencer, frontend/tuner attachment, feed polling thread, and suspend/resume.
- Important symbols/config: page/table DMA formats (`pt1_buffer_page`, `pt1_table_page`), stream count `PT1_NR_ADAPS`, per-adapter wrapper `struct pt1_adapter`, demod init tables for 20/25 MHz, register helpers (`pt1_*`), polling/filter path (`pt1_thread()`, `pt1_filter()`), custom I2C command emitter (`pt1_i2c_*`), and frontend power wrappers (`pt1_set_voltage()`, `pt1_sleep()`, `pt1_wakeup()`).
- Dependencies/integration: depends on TC90522, QM1D1B0004, DVB PLL, DVB demux/dev APIs, and PCI DMA. Probe performs low-level board sync/unlock/reset, builds DMA table chains, registers a software I2C adapter, then probes frontends.
- Risks/study notes: transport parsing reconstructs 188-byte TS packets from 32-bit “upackets” and logs stream-counter discontinuities; I2C master only supports write and write-then-read up to 4 read bytes; power/reset sequencing is tightly board-specific and duplicated in resume.

## `sources/bpf-next/drivers/media/pci/pt3/Kconfig`
- Purpose: Kconfig entry for Earthsoft PT3.
- Important symbols/config: `CONFIG_DVB_PT3` depends on `DVB_CORE && PCI && I2C`, selecting `DVB_TC90522`, `MEDIA_TUNER_QM1D1C0042`, and `MEDIA_TUNER_MXL301RF`.
- Dependencies/integration: aligns with PT3’s mixed ISDB-S/ISDB-T frontend topology in `pt3.c`.
- Risks/study notes: no explicit firmware symbol because board-specific init is partly hidden in on-card ROM sequences, not external firmware files.

## `sources/bpf-next/drivers/media/pci/pt3/Makefile`
- Purpose: build description for the PT3 driver.
- Important symbols/config: builds `earth-pt3.o` from `pt3.o`, `pt3_i2c.o`, and `pt3_dma.o`.
- Dependencies/integration: includes frontend and tuner header search paths for direct driver coupling.
- Risks/study notes: the file split mirrors driver architecture cleanly: core/probe, DMA engine, and custom I2C transport.

## `sources/bpf-next/drivers/media/pci/pt3/pt3.c`
- Purpose: PT3 core driver handling PCI probe/remove, frontend attachment, tuner/LNB/LNA shared-power control, FE initialization sequencing, DMA fetch-thread lifecycle, and PM suspend/resume.
- Important symbols/config: module params `one_adapter` and `num_bufs`; `adap_conf[]` for the 4 FE slots; helper `pt3_demod_write()`; shared power controls `pt3_lnb_ctrl()`, `pt3_set_tuner_power()`, `pt3_set_lna()`, `pt3_set_voltage()`; board init `pt3_fe_init()`; streaming lifecycle `pt3_start_streaming()`/`pt3_stop_streaming()`.
- Dependencies/integration: depends on `pt3.h`, external TC90522/QM1D1C0042/MxL301RF modules, and helper subsystems in `pt3_dma.c` and `pt3_i2c.c`. Probe uses managed PCI mapping, registers one I2C adapter, creates FE adapters, then runs hidden ROM-based demod/tuner init.
- Risks/study notes: power resources are shared across FE pairs, so refcount bugs would affect unrelated tuners; initial tuning is mandatory per comments to avoid in-module tuner interference; `one_adapter` changes DVB adapter ownership model and makes FE lookup indirect.

## `sources/bpf-next/drivers/media/pci/pt3/pt3.h`
- Purpose: shared PT3 header defining register layout, I2C command buffer, DMA descriptor/data structures, board/adapter objects, per-FE static configuration, and cross-file prototypes.
- Important symbols/config: MMIO registers (`REG_*`, DMA offsets), I2C limits (`PT3_I2C_MAX`), DMA sizing constants (`DATA_XFER_SZ`, `DATA_BUF_XFERS`, `MAX_DATA_BUFS`), `struct xfer_desc`, `struct pt3_adapter`, and `struct pt3_board`.
- Dependencies/integration: consumed by `pt3.c`, `pt3_dma.c`, and `pt3_i2c.c`; includes tuner/demod configs for TC90522, MxL301RF, and QM1D1C0042.
- Risks/study notes: DMA geometry is constrained so transfers never cross 4 GiB and `(num_bufs * DATA_BUF_SZ)` stays TS-packet aligned; shared-power counters live on `pt3_board`, not per adapter.

## `sources/bpf-next/drivers/media/pci/pt3/pt3_dma.c`
- Purpose: PT3 DMA buffer allocation, descriptor-ring construction, start/stop control, and transport packet extraction from the DMA ring.
- Important symbols/config: `PT3_ACCESS_UNIT`, canary byte `PT3_BUF_CANARY`, `get_dma_base()` FE-to-register mapping, `pt3_start_dma()`, `pt3_stop_dma()`, `pt3_alloc_dmabuf()`, `pt3_init_dmabuf()`, and `pt3_proc_dma()`.
- Dependencies/integration: used by `pt3.c` streaming threads; descriptor/data buffers are allocated coherently against the PCI device and then fed into `dvb_dmx_swfilter_packets()`.
- Risks/study notes: DMA completion is polled indirectly by watching canary bytes in memory rather than explicit interrupts; `pt3_proc_dma()` has a wraparound path when an access unit spans buffer end; FE indices 1 and 2 are swapped in `get_dma_base()`, which is easy to miss.

## `sources/bpf-next/drivers/media/pci/pt3/pt3_i2c.c`
- Purpose: PT3 custom I2C engine driver, translating Linux `i2c_msg`s into a nibble-encoded command stream executed by FPGA logic and on-card ROM microprograms.
- Important symbols/config: command memory addresses (`PT3_CMD_ADDR_*`), I2C status bits, `enum ctl_cmd`, command-buffer builders (`put_start`, `put_byte_write`, `put_byte_read`, `put_stop`), transaction executor `send_i2c_cmd()`, and public entrypoints `pt3_i2c_master_xfer()`, `pt3_init_all_demods()`, `pt3_init_all_mxl301rf()`.
- Dependencies/integration: depends on `pt3_board->regs[]` and `pt3_i2cbuf` from `pt3.h`; registered as the Linux adapter algo in `pt3.c`; hidden ROM scripts are invoked for bulk demod/tuner init.
- Risks/study notes: readback data for read messages is copied sequentially from internal RAM after command execution; `I2C_M_RECV_LEN` is explicitly unsupported; command packing assumes enough internal buffer space for the translated sequence.

## `sources/bpf-next/drivers/media/pci/saa7134/Kconfig`
- Purpose: Kconfig for the Philips SAA7134 family, including base analog video driver, ALSA audio, remote-control support, DVB/ATSC extension, and GO7007 encoder integration.
- Important symbols/config: `VIDEO_SAA7134`, `VIDEO_SAA7134_ALSA`, `VIDEO_SAA7134_RC`, `VIDEO_SAA7134_DVB`, and `VIDEO_SAA7134_GO7007`; each has distinct dependency/select sets.
- Dependencies/integration: `VIDEO_SAA7134_DVB` pulls in `VIDEOBUF2_DVB` and many demod/tuner helpers, showing the analog core is extended by separate DVB modules rather than being self-contained.
- Risks/study notes: this file defines a layered module family, so build/test impact depends strongly on which feature subset is enabled.

## `sources/bpf-next/drivers/media/pci/saa7134/Makefile`
- Purpose: build description for the saa7134 driver family.
- Important symbols/config: core module `saa7134.o` is assembled from card/core/i2c/TS/audio/VBI/video sources plus optional RC input; separate modules exist for `saa7134-empress`, `saa7134-go7007`, `saa7134-alsa`, and `saa7134-dvb`.
- Dependencies/integration: include paths cover tuner, DVB frontend, and go7007 headers, matching the split optional feature modules from Kconfig.
- Risks/study notes: unlike the smaller drivers above, this subsystem is intentionally decomposed into multiple companion modules, so behavior is distributed rather than centralized.
