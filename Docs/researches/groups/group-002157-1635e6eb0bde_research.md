## `sources/bpf-next/drivers/media/pci/bt8xx/dvb-bt8xx.c`
- Purpose: Bt8xx-based DVB bridge driver tying the `bt878` DMA engine to Linux DVB demux/frontend infrastructure for several board variants.
- Important symbols: `dvb_bt8xx_work()` feeds captured TS blocks into `dvb_dmx_swfilter[_204]`; `dvb_bt8xx_start_feed()`/`stop_feed()` refcount active demux feeds and start/stop DMA; `frontend_init()` selects per-board demod/tuner attach/config paths; `dvb_bt8xx_probe()` sets GPIO/DMA mode per board and binds the matching `bt878`.
- Dependencies: Linux DVB core (`dvb_register_adapter`, `dvb_dmx_init`, `dvb_net_init`), `bttv` GPIO helpers, `bt878` global device list, many frontend drivers (`mt352`, `zl10353`, `sp887x`, `dst`, `cx24110`, `or51211`, `lgdt330x`, `simple_tuner`).
- Integration role: Core runtime for legacy PCI TV/DVB cards; this file owns probing, frontend attach, demux setup, TS handoff, and teardown.
- Risks: board-specific magic GPIO values and PLL/tuner tables are hardware-fragile; `dvb_bt8xx_878_match()` ignores `bttv_nr` and depends on PCI slot equality/global arrays; many `i2c_transfer`/`mt352_write` calls ignore return values; unload path frees `card` but not DST `state` explicitly after attach.
- Study notes: The switch in `frontend_init()` is the board support matrix; `dvb_bt8xx_load_card()` shows the standard DVB demux frontend topology; tuner helpers encode vendor-specific frequency-to-register logic.

## `sources/bpf-next/drivers/media/pci/bt8xx/dvb-bt8xx.h`
- Purpose: local data model and frontend include hub for the Bt8xx DVB driver.
- Important symbols: `struct dvb_bt8xx_card` holds synchronization (`lock`), feed count, DVB adapter/demux/dmxdev/frontend state, GPIO/DMA mode values, I2C adapter, and attached DVB frontend.
- Dependencies: pulls in `bttv.h`, `dvbdev.h`, `dvb_net.h`, and all frontend config headers used by `dvb-bt8xx.c`.
- Integration role: shared contract between probe/runtime code and frontend/tuner callbacks, especially via `fe->dvb->priv`.
- Risks: header is tightly coupled to many frontend headers, so build dependencies are broad; no ownership comments for `bt`/`fe`.
- Study notes: `gpio_mode`, `op_sync_orin`, and `irq_err_ignore` are the per-board hardware knobs passed into `bt878_start()`.

## `sources/bpf-next/drivers/media/pci/cobalt/Kconfig`
- Purpose: build-time enablement for the Cisco Cobalt PCIe media driver.
- Important configuration: `VIDEO_COBALT` requires V4L2, I2C, PCI MSI, MTD, sound, and either GPIO+no built-in `ADV7511` conflict or `COMPILE_TEST`; selects media controller, subdev API, `I2C_ALGOBIT`, `SND_PCM`, ADV76xx/7511 receivers/transmitters, and `VIDEOBUF2_DMA_SG`.
- Dependencies: explicit coupling to HDMI receiver/transmitter subdrivers and DMA-SG buffer backend.
- Integration role: documents that this driver is a framework example using modern media APIs.
- Risks: the `DRM_I2C_ADV7511=n` dependency means config interactions can silently exclude the driver.
- Study notes: Kconfig shows the driver spans V4L2, ALSA, flash/MTD, and custom PCIe DMA.

## `sources/bpf-next/drivers/media/pci/cobalt/Makefile`
- Purpose: object composition for the `cobalt` module.
- Important configuration: `cobalt-objs` aggregates PCI core, IRQ, V4L2, I2C, DMA, CPLD, flash, and ALSA files; `obj-$(CONFIG_VIDEO_COBALT)` builds `cobalt.o`.
- Dependencies: mirrors the runtime split across subsystems.
- Integration role: confirms ALSA support is built into the main `cobalt` module rather than a separate module.
- Study notes: useful as a map of the driver’s primary source files.

## `sources/bpf-next/drivers/media/pci/cobalt/cobalt-alsa-main.c`
- Purpose: ALSA card wrapper for one Cobalt audio stream.
- Important symbols: `cobalt_alsa_init()` allocates `snd_card`, binds `struct snd_cobalt_card`, sets names, creates PCM via `snd_cobalt_pcm_create()`, and registers the card; `cobalt_alsa_exit()` frees it.
- Dependencies: ALSA core plus `struct cobalt_stream` from the main driver.
- Integration role: bridges a per-stream video/audio pipeline into an ALSA device, storing backpointer in `s->alsa`.
- Risks: error path does both `snd_card_free(sc)` and `kfree(cobsc)` although private free also frees `cobsc`, so lifetime needs scrutiny; comments reference ALSA driver-writing steps but no locking is present around `s->alsa`.
- Study notes: naming uses `cobalt->instance` and `video_channel`, so each stream gets a distinct ALSA identity.

## `sources/bpf-next/drivers/media/pci/cobalt/cobalt-alsa-pcm.c`
- Purpose: PCM capture/playback implementation for HDMI audio carried through Cobalt VB2 queues.
- Important symbols: hardware caps in `snd_cobalt_hdmi_capture`/`snd_cobalt_playback`; `sample_cpy()` and `pb_sample_cpy()` remap/repack 8-channel HDMI sample ordering; `alsa_fnc()`/`alsa_pb_fnc()` are VB2 thread callbacks; capture/playback `open/close/prepare/trigger/pointer` ops manage `vb2_thread_start/stop`.
- Dependencies: ALSA PCM core, VB2 queue threading, `struct cobalt_stream` queues populated by the video driver.
- Integration role: consumes/produces payloads from the same DMA-backed queue infrastructure as video, exposing them as ALSA PCM streams.
- Risks: sample packing assumes fixed 8*4-byte HDMI framing and hardcoded channel map; no explicit locking around several state fields except pointer updates; playback uses `pb_count`/`pb_pos` modulo logic that is easy to misread and could underrun silently.
- Study notes: capture copies from hardware packet layout into ALSA interleaved frames; playback inverts that transformation back into the transport format.

## `sources/bpf-next/drivers/media/pci/cobalt/cobalt-alsa-pcm.h`
- Purpose: minimal prototype header for PCM creation.
- Important symbols: `snd_cobalt_pcm_create(struct snd_cobalt_card *cobsc)`.
- Dependencies: relies on `struct snd_cobalt_card` being visible from `cobalt-alsa.h`.
- Integration role: separates ALSA card setup from PCM implementation.
- Study notes: intentionally tiny; all state lives elsewhere.

## `sources/bpf-next/drivers/media/pci/cobalt/cobalt-alsa.h`
- Purpose: ALSA-side state container for a Cobalt stream.
- Important symbols: `struct snd_cobalt_card` tracks stream/card pointers, capture ring position, playback ring position, active substreams, and playback-enabled flag.
- Dependencies: depends on `struct cobalt_stream` and ALSA substream types.
- Integration role: shared state between `cobalt-alsa-main.c`, `cobalt-alsa-pcm.c`, and the main Cobalt stream object.
- Risks: fields are manipulated from ALSA callbacks and VB2 worker threads with limited visible synchronization.
- Study notes: `alsa_record_cnt`/`alsa_playback_cnt` gate shared VB2 thread lifetime.

## `sources/bpf-next/drivers/media/pci/cobalt/cobalt-cpld.c`
- Purpose: CPLD bus access, status reporting, and SI570 clock programming for Cobalt.
- Important symbols: `cpld_read()`/`cpld_write()` use BAR1 bus windowing; `cobalt_cpld_status()` dumps board telemetry; `multipliers[]` enumerates legal SI570 `hsdiv*n1` products; `cobalt_cpld_set_freq()` computes/register-programs SI570 output frequency with verification retries.
- Dependencies: `cobalt_bus_read32/write32`, CPLD register map conventions, BAR1 bus bridge.
- Integration role: supports diagnostics and output timing generation, especially for HDMI output clock setup in V4L2 path.
- Risks: clock programming is heavily hardware-specific and only validates register echo, not actual output lock; `cpld_write()` uses a `u16 val` but calls a 32-bit bus write helper; magic constants and retry semantics are undocumented beyond comments.
- Study notes: this file is the only place where user-requested output pixel clock is converted into SI570 register fields.

## `sources/bpf-next/drivers/media/pci/cobalt/cobalt-cpld.h`
- Purpose: CPLD API surface.
- Important symbols: `cobalt_cpld_status()`, `cobalt_cpld_set_freq()`.
- Dependencies: `struct cobalt`.
- Integration role: consumed by V4L2 status logging and output enable path.
- Study notes: narrow interface; implementation detail stays in `.c`.

## `sources/bpf-next/drivers/media/pci/cobalt/cobalt-driver.c`
- Purpose: top-level PCI probe/remove and subsystem orchestration for Cobalt.
- Important symbols: `cobalt_setup_pci()` enables device, validates PCIe lane width, maps BARs, disables interrupts, allocates MSI, requests IRQ, initializes DMA; `cobalt_stream_struct_init()` maps logical streams to DMA/video channels; `cobalt_subdevs_init()` and `_hsma_init()` instantiate ADV7604/ADV7842/ADV7511 subdevices and EDID; `cobalt_probe()` sequences full initialization; `cobalt_remove()` tears it down.
- Dependencies: PCI, V4L2 subdev framework, custom I2C buses, Omnitek DMA, flash, ALSA, ADV76xx/7511 chips.
- Integration role: central composition root; all Cobalt submodules hang off the `struct cobalt` created here.
- Risks: several init steps return early after partial hardware programming; `cobalt_subdevs_hsma_init()` has fallback RX/TX probe behavior that depends on reset/power bits and can be subtle; PCIe lane-width check fails probe if seating looks wrong.
- Study notes: read `cobalt_probe()` as the architecture outline; `edid[]` is baked into the driver and pushed into HDMI receivers.

## `sources/bpf-next/drivers/media/pci/cobalt/cobalt-driver.h`
- Purpose: master internal header for constants, memory map macros, structures, and BAR/bus helpers.
- Important symbols: stream counts and node IDs, system status/control bit definitions, BAR1 block bases, `struct cobalt_stream`, `struct cobalt`, inline MMIO helpers, and bus access helpers (`cobalt_bus_read32`, `cobalt_bus_write16/32`).
- Dependencies: V4L2/VB2 core, PCI/I2C/workqueue primitives, generated FPGA memmap headers.
- Integration role: shared ABI between all Cobalt source files and the generated register-package headers.
- Risks: many macros encode hardware layout directly; `cobalt_bus_write32()` takes `u16 data`, which looks mismatched for a 32-bit write helper; stream array is sized to `DMA_CHANNELS_MAX` while higher-level code assumes specific indices.
- Study notes: this header is the key map for BAR0 DMA registers vs BAR1 FPGA/CPLD/flash registers.

## `sources/bpf-next/drivers/media/pci/cobalt/cobalt-flash.c`
- Purpose: expose onboard NOR flash through Linux MTD using the BAR1 bus bridge.
- Important symbols: static `cobalt_flash_map`; `flash_read16()`, `flash_write16()`, `flash_copy_from()`, `flash_copy_to()` implement map operations; `cobalt_flash_probe()` attaches via `cfi_probe`; `cobalt_flash_remove()` unregisters and destroys the map.
- Dependencies: MTD map/CFI layer and `cobalt_bus_*` helpers.
- Integration role: optional board-management path giving kernel access to onboard flash memory.
- Risks: `cobalt_flash_map` is file-static/global, so multiple cards would share mutable map state; `flash_copy_to()` logs every write; no partitioning is described.
- Study notes: the flash is viewed through the same indirect bus window as CPLD access, not direct PCI memory.

## `sources/bpf-next/drivers/media/pci/cobalt/cobalt-flash.h`
- Purpose: flash probe/remove declarations.
- Important symbols: `cobalt_flash_probe()`, `cobalt_flash_remove()`.
- Integration role: called from PCI probe/remove.
- Study notes: no extra state beyond `cobalt->mtd`.

## `sources/bpf-next/drivers/media/pci/cobalt/cobalt-i2c.c`
- Purpose: custom I2C master implementation for FPGA-hosted I2C controllers on Cobalt.
- Important symbols: `struct cobalt_i2c_regs` models the core register layout; `cobalt_tx_bytes()`/`cobalt_rx_bytes()` perform polling transfers; `cobalt_stop()` works around broken hardware STOP timing; `cobalt_xfer()` implements Linux `master_xfer`; `cobalt_i2c_init()` resets/programs each controller, creates `i2c_adapter`s; `cobalt_i2c_exit()` removes them.
- Dependencies: Linux I2C core and BAR1 MMIO.
- Integration role: all HDMI receiver/transmitter subdevice attachment depends on these adapters.
- Risks: `cobalt_i2c_init()` returns immediately on first timeout/add-adapter failure when `cobalt_ignore_err` is set, potentially skipping later adapters; exit logs use `cobalt_err` for normal unregisters; heavy polling with jiffies timeouts may be fragile under load.
- Study notes: this is not bit-banging despite `I2C_ALGOBIT` being selected elsewhere; it drives a small hardware I2C core directly.

## `sources/bpf-next/drivers/media/pci/cobalt/cobalt-i2c.h`
- Purpose: I2C lifecycle declarations.
- Important symbols: `cobalt_i2c_init()`, `cobalt_i2c_exit()`.
- Integration role: invoked only from top-level driver init/teardown.
- Study notes: interface is intentionally narrow.

## `sources/bpf-next/drivers/media/pci/cobalt/cobalt-irq.c`
- Purpose: interrupt handler and deferred work for DMA completion and HDMI subdevice IRQs.
- Important symbols: `cobalt_dma_stream_queue_handler()` returns completed buffers and manages unstable-input/freewheel/CVI state transitions; `cobalt_irq_handler()` clears DMA/system interrupts, dispatches per-stream DMA completion, flags ADV IRQ work, tracks counters; `cobalt_irq_work_handler()` calls subdev ISR hooks and re-enables masks; `cobalt_irq_log_status()` reports/reset counters.
- Dependencies: BAR0 DMA status, BAR1 system IRQ mask/edge registers, VB2 buffer queues, generated register maps for CVI/video-measure/freewheel/clock-loss blocks.
- Integration role: critical runtime nexus between FPGA DMA, input lock monitoring, and userspace buffer completion.
- Risks: complex state machine for unstable frames and freewheel can drop or misclassify frames; direct `pr_err("no buffers!")` on IRQ path suggests unexpected queue starvation; mask/edge manipulation is subtle and hardware-coupled.
- Study notes: if studying capture reliability, start here plus `cobalt_start_streaming()` in V4L2 code.

## `sources/bpf-next/drivers/media/pci/cobalt/cobalt-irq.h`
- Purpose: IRQ API declarations.
- Important symbols: `cobalt_irq_handler()`, `cobalt_irq_work_handler()`, `cobalt_irq_log_status()`.
- Integration role: shared between driver core and V4L2 logging.
- Study notes: work handler separation reflects subdev interrupt handling outside hard IRQ context.

## `sources/bpf-next/drivers/media/pci/cobalt/cobalt-omnitek.c`
- Purpose: Omnitek scatter-gather DMA controller support and descriptor construction.
- Important symbols: DMA capability/status bit definitions; `omni_sg_dma_start()`, `omni_sg_dma_abort_channel()`, `is_dma_done()`, `omni_sg_dma_init()`; descriptor helpers `descriptor_list_create`, `chain`, `loopback`, `end_of_chain`, `interrupt_enable/disable`, `allocate/free`.
- Dependencies: BAR0 DMA engine registers, Linux scatterlists, coherent DMA allocations.
- Integration role: lower-level DMA backend used by VB2 streaming for video/audio capture and output.
- Risks: descriptor generation depends on exact stride/width semantics and hardcoded local markers `0x11111111`/`0x22222222`; several alignment assumptions only `WARN_ON`; descriptor chaining bugs would directly corrupt DMA flow.
- Study notes: `descriptor_list_create()` is the main translation from Linux SG buffers to Omnitek hardware descriptors.

## `sources/bpf-next/drivers/media/pci/cobalt/cobalt-omnitek.h`
- Purpose: DMA descriptor format and helper prototypes.
- Important symbols: `struct sg_dma_descriptor`, all descriptor/DMA function declarations.
- Dependencies: `scatterlist`, `struct cobalt`, `struct cobalt_stream`.
- Integration role: contract between V4L2 buffer code and DMA engine support.
- Study notes: descriptor fields are raw hardware layout, not abstracted.

## `sources/bpf-next/drivers/media/pci/cobalt/cobalt-v4l2.c`
- Purpose: main V4L2/VB2 userspace interface for Cobalt video and audio-associated streams.
- Important symbols: VB2 ops (`cobalt_queue_setup`, `cobalt_buf_init`, `cobalt_buf_queue`, `cobalt_start_streaming`, `cobalt_stop_streaming`); input/output hardware programming in `cobalt_enable_input()`/`cobalt_enable_output()`; extensive ioctl handlers for timings, format, EDID, input/output selection, status logging; `cobalt_node_register()` wires each stream into V4L2 or ALSA.
- Dependencies: VB2 DMA-SG, V4L2 subdev APIs, generated register maps, DMA descriptor helpers, CPLD clock setter, ALSA bridge.
- Integration role: user-visible face of the Cobalt driver, owning format negotiation, stream lifecycle, DMA queueing, and node registration.
- Risks: many pathways assume fixed HDMI/generator timing models; audio streams reuse VB2 queue objects but are not registered as V4L2 devices, which makes stream semantics non-obvious; start/stop paths manipulate several FPGA blocks and depend on interrupt-driven state recovery.
- Study notes: `cobalt_node_register()` reveals the stream taxonomy: video nodes for non-audio streams, ALSA devices for audio streams, dummy nodes when subdevices are absent.

## `sources/bpf-next/drivers/media/pci/cobalt/cobalt-v4l2.h`
- Purpose: V4L2 node registration declarations.
- Important symbols: `cobalt_nodes_register()`, `cobalt_nodes_unregister()`.
- Integration role: called from probe/remove after subdevices are ready.
- Study notes: no additional shared state.

## `sources/bpf-next/drivers/media/pci/cobalt/m00233_video_measure_memmap_package.h`
- Purpose: generated/register-package header for the video-measure FPGA block.
- Important symbols: `struct m00233_video_measure_regmap` and masks for IRQ status, control, trigger, timeout, and init-done state.
- Dependencies: consumed by IRQ and stream-start code.
- Integration role: lets driver validate measured active area/sync timing and detect unstable input before enabling CVI/freewheel transitions.
- Risks: raw hardware ABI; any HDL change would break driver assumptions.
- Study notes: `M00233_STATUS_BITMAP_INIT_DONE_MSK` and active-area IRQ bits are central to unstable-frame handling.

## `sources/bpf-next/drivers/media/pci/cobalt/m00235_fdma_packer_memmap_package.h`
- Purpose: generated register ABI for the FDMA packer block.
- Important symbols: one-register `struct m00235_fdma_packer_regmap`; enable, pack-format, and endianness masks.
- Dependencies: programmed by `cobalt_enable_input()`.
- Integration role: selects how incoming pixel buses are packed into DMA memory (`YUYV`, `RGB24`, `BGR32` path variants).
- Study notes: the driver maps V4L2 pixel formats directly onto `PACK_FORMAT` values here.

## `sources/bpf-next/drivers/media/pci/cobalt/m00389_cvi_memmap_package.h`
- Purpose: generated register ABI for the CVI block.
- Important symbols: `control`, `frame_width`, `frame_height`, `freewheel_period`, `error_color`, `status`; enable/hsync/vsync polarity and lock/error masks.
- Dependencies: used in streaming init and IRQ lock-state monitoring.
- Integration role: hardware capture-input validator that must lock before frames are considered stable.
- Study notes: `M00389_STATUS_BITMAP_LOCK_MSK` gates transition out of unstable mode.

## `sources/bpf-next/drivers/media/pci/cobalt/m00460_evcnt_memmap_package.h`
- Purpose: generated ABI for a simple event counter block.
- Important symbols: `struct m00460_evcnt_regmap`; enable and clear masks.
- Dependencies: used when starting/stopping DMA for input streams.
- Integration role: per-stream frame/event counting, likely for debug/synchronization.
- Study notes: output uses a different event counter in the syncgen block.

## `sources/bpf-next/drivers/media/pci/cobalt/m00473_freewheel_memmap_package.h`
- Purpose: generated ABI for the freewheel block.
- Important symbols: `ctrl`, `status`, `active_length`, `total_length`, `data_width`, `output_color`, `clk_freq`; enable and force-freewheel masks.
- Dependencies: input streaming startup and IRQ recovery path.
- Integration role: synthesizes/pass-throughs video timing when input is unstable or absent.
- Study notes: `clk_freq` is also used to derive clock-loss thresholds.

## `sources/bpf-next/drivers/media/pci/cobalt/m00479_clk_loss_detector_memmap_package.h`
- Purpose: generated ABI for test-clock loss detection.
- Important symbols: `ctrl`, `status`, `ref_clk_cnt_val`, `test_clk_cnt_val`; `CLOCK_MISSING` bit.
- Dependencies: programmed in `cobalt_start_streaming()` and checked in IRQ handler.
- Integration role: early detection of missing pixel clock before enabling stable capture.
- Study notes: threshold uses 0.5% margin below nominal pixel clock per comment in V4L2 code.

## `sources/bpf-next/drivers/media/pci/cobalt/m00514_syncgen_flow_evcnt_memmap_package.h`
- Purpose: generated ABI for output sync generator / flow-control / event-counter block.
- Important symbols: timing registers for H/V sync/backporch/active/frontporch, `error_color`, `rd_status`, `rd_evcnt_count`; control bits for syncgen load/enable, output enable, event counter, and 16bpp format.
- Dependencies: programmed by `cobalt_enable_output()` and queried in `cobalt_log_status()`.
- Integration role: hardware programming model for HDMI output timing generation.
- Study notes: driver supports output `YUYV` and `BGR32`; `FORMAT_16_BPP` distinguishes those cases.

## `sources/bpf-next/drivers/media/pci/cx18/Kconfig`
- Purpose: build-time configuration for the cx18 MPEG encoder driver and its separate ALSA DMA-audio module.
- Important configuration: `VIDEO_CX18` depends on V4L2, DVB, PCI, I2C, RC, selects tuner/eeprom/cx2341x/cs5345 and several DVB/tuner subdrivers; `VIDEO_CX18_ALSA` depends on `VIDEO_CX18 && SND` and selects `SND_PCM`.
- Dependencies: shows cx18 spans encoder, DVB, tuner, remote-control, and optionally ALSA.
- Integration role: ALSA is split into a second module `cx18-alsa`.
- Study notes: unlike Cobalt, cx18 audio support is not built into the main module.

## `sources/bpf-next/drivers/media/pci/cx18/Makefile`
- Purpose: object composition for `cx18` and `cx18-alsa`.
- Important configuration: main module aggregates driver core, streams, firmware, GPIO, AV decoder, DVB, IO; `cx18-alsa` has `cx18-alsa-main.o` and `cx18-alsa-pcm.o`; extra include paths point at DVB frontends and tuner directories.
- Integration role: confirms ALSA is an extension module loaded separately from the encoder driver.
- Study notes: the include-path additions explain why tuner/frontend headers can be referenced directly elsewhere.

## `sources/bpf-next/drivers/media/pci/cx18/cx18-alsa-main.c`
- Purpose: standalone ALSA module attaching to already-loaded cx18 devices.
- Important symbols: `snd_cx18_init()` creates/registers the ALSA card; `cx18_alsa_load()` is assigned to global `cx18_ext_init` so main cx18 driver can call into the extension; module init/exit install/remove this hook and walk existing cx18 devices on unload.
- Dependencies: main cx18 driver exports `cx18_ext_init` and stream topology; ALSA core and V4L2 device registration.
- Integration role: dynamically layers ALSA PCM capture on top of cx18 PCM encoder stream.
- Risks: unload discovers devices via `driver_find("cx18", &pci_bus_type)` and `driver_for_each_device`, which couples to driver naming; many error paths log and return 0, masking failures.
- Study notes: this is extension-module plumbing, not the PCM datapath.

## `sources/bpf-next/drivers/media/pci/cx18/cx18-alsa-pcm.c`
- Purpose: ALSA PCM capture implementation consuming cx18 PCM encoder data.
- Important symbols: `snd_cx18_hw_capture` defines fixed 48 kHz stereo S16_LE caps; `cx18_alsa_announce_pcm_data()` copies encoder-produced PCM into ALSA ring buffer and advances period state; capture open/close claim/release the cx18 PCM stream and install/remove `cx->pcm_announce_callback`.
- Dependencies: cx18 stream/fileops/queue logic, ALSA PCM core.
- Integration role: callback endpoint for firmware/mailbox-delivered audio data from the main cx18 driver.
- Risks: `snd_cx18_pcm_trigger()` ignores `cmd` and always returns 0; open path sets `CX18_F_S_STREAMING` twice and relies on cx18 stream flags for mutual exclusion; capture buffer copy path uses only `snd_pcm_stream_lock`, while pointer read uses separate spinlock.
- Study notes: unlike Cobalt, data arrives from cx18 encoder callbacks, not VB2 queue threads.

## `sources/bpf-next/drivers/media/pci/cx18/cx18-alsa-pcm.h`
- Purpose: ALSA PCM prototype/header.
- Important symbols: `snd_cx18_pcm_create()` and exported callback `cx18_alsa_announce_pcm_data()`.
- Integration role: callback declaration is used by mailbox/stream code outside this snippet.
- Study notes: header documents that PCM data announcement originates outside ALSA code.

## `sources/bpf-next/drivers/media/pci/cx18/cx18-alsa.h`
- Purpose: shared ALSA state and logging/locking helpers for cx18.
- Important symbols: `struct snd_cx18_card`; `snd_cx18_lock()`/`unlock()` reuse `cx->serialize_lock`; debug/error/info macros prepend the V4L2 device name.
- Dependencies: `to_cx18()` from main driver, V4L2 device pointer held in the ALSA card.
- Integration role: synchronizes ALSA operations with normal cx18 V4L2 encoder control.
- Risks: macros depend on a local `v4l2_dev` variable naming convention; tight coupling to cx18 internals.
- Study notes: lock reuse is important because ALSA open/close manipulates the same encoder state as V4L2 paths.

## `sources/bpf-next/drivers/media/pci/cx18/cx18-audio.c`
- Purpose: cx18 board-level audio routing helper.
- Important symbols: `cx18_audio_set_io()` chooses audio input based on radio/user state, routes external mux subdevices, calls hardware audio-control subdevice, and programs internal `CX18_AUDIO_ENABLE` mux bits.
- Dependencies: board description (`cx18_card_audio_input`), V4L2 subdev routing, direct register IO helpers.
- Integration role: aligns board-specific mux chips and cx18 internal mux so audio capture path matches selected source.
- Risks: direct magic-register programming bypasses subdev abstraction for the internal mux; forced toggle when requested setting already matches suggests hardware latching quirks.
- Study notes: this is the high-level “select current audio source” entry point for cx18 cards.

## `sources/bpf-next/drivers/media/pci/cx18/cx18-audio.h`
- Purpose: declaration for cx18 audio routing setup.
- Important symbols: `cx18_audio_set_io(struct cx18 *cx)`.
- Integration role: used by broader cx18 control paths.
- Study notes: no extra state.

## `sources/bpf-next/drivers/media/pci/cx18/cx18-av-audio.c`
- Purpose: low-level CXADEC/CX25840-derived audio decoder control for cx18 AV block.
- Important symbols: `set_audclk_freq()` writes large PLL/src/mclk programming tables for 32/44.1/48 kHz and serial-vs-analog input modes; `cx18_av_audio_set_path()` switches between serial and analog-demod paths and coordinates microcontroller/reset; control helpers implement volume/bass/treble/balance/mute; `cx18_av_s_clock_freq()` and `cx18_av_audio_ctrl_ops` expose these to V4L2.
- Dependencies: direct AV register access helpers from `cx18-av-core.c`, AV state in `cx->av_state`, V4L2 controls.
- Integration role: owns audio clocking and user-facing audio controls for the on-chip AV decoder.
- Risks: register tables are hand-derived and hardware-sensitive; mute behavior differs significantly between serial and analog modes due to microcontroller interference; only three sample rates supported.
- Study notes: comments explain the crystal/PLL math and are essential context for sync/clock issues.

## `sources/bpf-next/drivers/media/pci/cx18/cx18-av-core.c`
- Purpose: main cx18 AV decoder subdevice implementation: register access, initialization, standard/input/audio routing, scaling, streaming, logging, and control registration.
- Important symbols: `cx18_av_write/read` helpers map byte/word access into cx18 register space; `cx18_av_initialize()` loads firmware and programs PLL/AFE/video defaults; `cx18_av_std_setup()` computes timing/filter/subcarrier values per TV standard; `set_input()` configures mux/AFE for composite/s-video/component/audio source combinations; V4L2 ops cover tuner/audio/video/vbi/pad control; `cx18_av_probe()` registers the subdevice and controls.
- Dependencies: cx18 core register IO, card definitions, V4L2 subdev/control framework, audio helper ops from `cx18-av-audio.c`, VBI helpers not shown here.
- Integration role: central analog AV decoder layer used by the broader cx18 encoder driver.
- Risks: extensive magic register programming and standard-specific timing math; input encoding packs multiple channel selections into bitfields and is easy to misuse; several paths assume only `MEDIA_BUS_FMT_FIXED` and interlaced analog video semantics.
- Study notes: this file is the best entry point for understanding cx18 analog front-end behavior; `cx18_av_probe()` shows all exposed controls and default inputs.
