## `sources/bpf-next/drivers/media/pci/ttpci/budget-core.c`
- Purpose: common SAA7146-based “budget” DVB core for DMA TS capture, DVB demux/net registration, I2C setup, DEBI bus access, and shared init/deinit hooks used by card-specific drivers.
- Important symbols/config: TS buffer geometry macros (`TS_WIDTH*`, `TS_HEIGHT_MASK*`, `TS_*BUFSIZE*`), module params `debug` and `bufsize`, capture control (`start_ts_capture`, `stop_ts_capture`), IRQ bottom half `vpeirq`, DEBI helpers `ttpci_budget_debiread/_debiwrite`, lifecycle entry points `ttpci_budget_init`, `ttpci_budget_deinit`, `ttpci_budget_init_hooks`.
- Dependencies: SAA7146 register helpers/macros, DVB core (`dvb_dmx_*`, `dvb_register_adapter`, `dvb_net_init`), I2C core, EEPROM MAC parsing, DMA sync APIs, workqueues, and `struct budget` from `budget.h`.
- Integration role: initializes the shared adapter state, allocates DMA backing (`grabbing` + page table), wires demux feed callbacks to TS capture, hooks frontend `read_status` so TS DMA starts only on lock, and exports symbols for sibling ttpci modules.
- Risks: `dma_buffer_size` is a global module parameter shared across boards; `budget_stop_feed` decrements `feeding` without visible underflow guard; frontend hook rewrites `dvb_frontend->ops.read_status` in place; warning logic in `vpeirq` is heuristic and only reports after repeated >80% usage.
- Study notes: the capture path is “frontend lock -> `budget_read_fe_status` -> start/stop DMA -> IRQ10 queues `vpeirq` -> `dvb_dmx_swfilter_packets`”. Card type and `video_port` drive different SAA7146 routing/register programming.

## `sources/bpf-next/drivers/media/pci/ttpci/budget.c`
- Purpose: card-specific budget DVB driver without analog/CI support; chooses frontend/tuner/LNB stack per PCI subsystem ID and registers as an SAA7146 extension.
- Important symbols/config: module param `diseqc_method`; GPIO-based DiSEqC/tone/voltage helpers (`Set22K`, `SendDiSEqCMsg`, `SetVoltage_Activy`); tuner parameter callbacks for several tuner/demod pairs; `frontend_init`; PCI ID table via `MAKE_BUDGET_INFO` / `MAKE_EXTENSION_PCI`.
- Dependencies: `budget-core` exported functions, many frontend/tuner drivers via `dvb_attach`, SAA7146 GPIO control, DVB frontend registration, PCI subsystem IDs for model detection.
- Integration role: `budget_attach` allocates `struct budget`, calls `ttpci_budget_init`, runs `frontend_init`, then applies `ttpci_budget_init_hooks`; `budget_detach` unregisters frontend then tears down the shared core.
- Risks: frontend detection is heavily heuristic for some boards (`0x4f60` subtype probing); `tt1600_stv090x_config` is a writable static config that is mutated after tuner attach, so configuration is shared across all devices; many attach paths log missing companion chips but continue with partial functionality until a hard failure path.
- Study notes: subsystem-device dispatch is the key map here. Each branch typically attaches demod first, then installs tuner `set_params`, then optional LNB power-control companion devices.

## `sources/bpf-next/drivers/media/pci/ttpci/budget.h`
- Purpose: shared public header for the budget driver family.
- Important symbols/config: `budget_debug` and `dprintk`; `TS_SIZE`; `struct budget_info`; `struct budget` holding DVB, I2C, DMA buffer/page-table, work items, demux/frontend state, locks, and frontend hook state; card type enums (`BUDGET_*`); `MAKE_BUDGET_INFO` helper macro.
- Dependencies: DVB core headers, Linux module/workqueue/mutex headers, SAA7146 driver interface.
- Integration role: defines the ABI between `budget-core.c`, `budget.c`, and other sibling drivers using the exported `ttpci_budget_*` functions.
- Risks: several helper macros assume local symbol names (`budget_extension` via `MAKE_BUDGET_INFO`); `struct budget` includes fields like `fidb_bh_work` that are not used in the visible subset, so consumers need external context.
- Study notes: the struct cleanly separates shared transport capture state (`grabbing`, `pt`, `ttbp`, `feeding`) from DVB registration state (`demux`, `dmxdev`, `dvb_adapter`, `dvb_frontend`).

## `sources/bpf-next/drivers/media/pci/tw5864/Kconfig`
- Purpose: build-time option for the TW5864 V4L2 driver.
- Important symbols/config: `CONFIG_VIDEO_TW5864`, tristate, depends on `VIDEO_DEV && PCI`, selects `VIDEOBUF2_DMA_CONTIG`.
- Dependencies: Kconfig media/PCI symbols and vb2 contiguous DMA support.
- Integration role: enables compilation of the `tw5864` module.
- Risks: only `VIDEOBUF2_DMA_CONTIG` is selected here; other runtime expectations come from source code/includes rather than Kconfig.
- Study notes: module name is explicitly documented as `tw5864`.

## `sources/bpf-next/drivers/media/pci/tw5864/Makefile`
- Purpose: object composition for the TW5864 module.
- Important symbols/config: `tw5864-objs := tw5864-core.o tw5864-video.o tw5864-h264.o tw5864-util.o`; `obj-$(CONFIG_VIDEO_TW5864) += tw5864.o`.
- Dependencies: `CONFIG_VIDEO_TW5864`.
- Integration role: shows the driver is split into probe/IRQ core, V4L2 video path, H.264 header generation, and indirect-register utilities.
- Risks: none in build logic visible here.
- Study notes: no separate audio object in this driver; scope is video/H.264.

## `sources/bpf-next/drivers/media/pci/tw5864/tw5864-core.c`
- Purpose: PCI probe/remove and top-level interrupt handling for TW5864 multimedia capture/encoder hardware.
- Important symbols/config: `DRIVER_NAME`, `video_nr[]` module param, PCI ID table, `tw5864_irqmask_apply`, IRQ handler `tw5864_isr`, sub-ISRs `tw5864_h264_isr` and `tw5864_timer_isr`, probe/remove (`tw5864_initdev`, `tw5864_finidev`).
- Dependencies: V4L2 device registration, PCI managed resource helpers (`pcim_*`, `devm_request_irq`), MMIO helpers/macros from `tw5864.h`, and video subsystem init/fini from `tw5864-video.c`.
- Integration role: sets up MMIO and IRQs, reports hardware/H.264 core revisions, delegates per-frame processing to the video module, and advances the single hardware encoder across inputs in round-robin fashion.
- Risks: unknown interrupt bits are only logged after clearing all interrupt status; H.264 ring overflow drops frames with an error; timer ISR silently returns if encoder is busy, so starvation/debugging depends on external timing and state.
- Study notes: the hardware has one encoder engine shared across inputs. Timer IRQ polls for fresh raw frames per channel; VLC-done IRQ finalizes encoded output and re-arms DMA addresses for the next output buffers.

## `sources/bpf-next/drivers/media/pci/tw5864/tw5864-h264.c`
- Purpose: software generation of H.264 SPS/PPS/slice headers that are prepended to the hardware-produced VLC payload.
- Important symbols/config: bitstream writer `struct bs`; Exponential-Golomb helpers (`bs_write_ue`, `bs_write_se`); RBSP generators `tw5864_h264_gen_sps_rbsp`, `tw5864_h264_gen_pps_rbsp`, `tw5864_h264_gen_slice_head`; public emitters `tw5864_h264_put_stream_header`, `tw5864_h264_put_slice_header`.
- Dependencies: `ilog2`/`fls`, `MAX_GOP_SIZE` from `tw5864.h`, hardware output framing assumptions in `tw5864-video.c`.
- Integration role: fills the userspace-visible H.264 elementary stream with mandatory headers that the hardware encoder does not emit itself.
- Risks: buffer exhaustion handling is silent/coarse (`bs_write` stops when near end; callers do not get explicit truncation); no start-code emulation prevention is done here, so correctness depends on later processing in `tw5864_handle_frame`.
- Study notes: SPS/PPS are baseline-profile, fixed-structure headers; slice header generation exposes `tail_nb_bits`/`tail` so the raw VLC payload can be bit-aligned onto the software-generated prefix.

## `sources/bpf-next/drivers/media/pci/tw5864/tw5864-reg.h`
- Purpose: register and bitfield map for TW5864 direct, indirect, PCI-master, audio, video, DDR, and interrupt spaces.
- Important symbols/config: large sets of `TW5864_*` offsets/bit masks, including encoder control (`TW5864_DSP*`, `TW5864_VLC*`), interrupts (`TW5864_INTR_*`, `TW5864_PCI_INTR_*`), indirect decoder/audio registers, and DMA/DDR control.
- Dependencies: used by all TW5864 source files through `tw5864.h`.
- Integration role: the hardware contract for MMIO access; comments encode substantial behavioral knowledge missing from formal APIs.
- Risks: several comments explicitly mark registers/bit meanings as undeclared/guessed; consumers must treat some definitions as reverse-engineered rather than authoritative.
- Study notes: this file is essential for understanding the driver. The visible code uses only a subset, but the comments document frame formats, interrupt routing, indirect register access, and audio/video channel layout.

## `sources/bpf-next/drivers/media/pci/tw5864/tw5864-util.c`
- Purpose: helpers for indirect-address-space byte reads/writes.
- Important symbols/config: `tw5864_indir_writeb`, `tw5864_indir_readb`; fixed retry count `30000`; use of `TW5864_IND_CTL`, `TW5864_IND_DATA`, `TW5864_RW`, `TW5864_ENABLE`.
- Dependencies: MMIO helpers/macros from `tw5864.h`, indirect-access register definitions from `tw5864-reg.h`.
- Integration role: isolates the chip’s indirect access protocol so the rest of the driver can treat front-end/video-decoder registers as byte-addressable.
- Risks: polling has no delay/backoff and only logs on exhaustion; operations do not return error codes, so callers cannot distinguish stale data from success after timeout.
- Study notes: write path waits for idle, writes data, then triggers control; read path waits, triggers, waits again, then reads data.

## `sources/bpf-next/drivers/media/pci/tw5864/tw5864-video.c`
- Purpose: V4L2 capture path, encoder programming, buffer management, frame completion, motion-detection events, and per-input device registration for TW5864.
- Important symbols/config: large static hardware tables (`forward_quantization_table`, `inverse_quantization_table`, `encoder_vlc_lookup_table`, lambda tables); queue ops (`tw5864_queue_setup`, `tw5864_buf_queue`, streaming start/stop); control handler `tw5864_s_ctrl`; input enable/disable and `tw5864_request_encoded_frame`; frame worker `tw5864_handle_frame_work`; header prep `tw5864_prepare_frame_headers`.
- Dependencies: vb2 DMA-contig, V4L2 ioctls/controls/events, TW5864 MMIO/indirect register helpers, H.264 header helpers, coherent DMA buffers allocated in `tw5864_video_init`.
- Integration role: owns the user-facing `/dev/video*` nodes, configures per-channel capture geometry and rate control, turns hardware VLC/MV DMA buffers into H.264 byte streams, and emits motion-detection events on P-frames.
- Risks: `tw5864_video_input_init` programs auto-detect registers with `video_nr` instead of the channel index, which is suspicious because those macros are channel-addressed; `tw5864_encoder_tables_upload` writes both forward and inverse quantization tables to the same `TW5864_QUAN_TAB` address range, so the second loop overwrites the first; `enable_input` hard-codes `input->resolution = D1`, making other resolution branches dead in the visible path; ADV_DEBUG indirect register handlers pass the mapped `reg->reg` value to `tw_indir_*`, not the stripped indirect address.
- Study notes: the output stream is assembled as `software SPS/PPS/slice header + hardware VLC payload with start-code emulation prevention`. Motion detection is not using documented chip-side MD blocks here; it derives a heuristic metric from motion-vector DMA data.

## `sources/bpf-next/drivers/media/pci/tw5864/tw5864.h`
- Purpose: common TW5864 driver header defining device/input/frame state and MMIO helper macros.
- Important symbols/config: constants (`TW5864_INPUTS`, `MD_CELLS_*`, `H264_VLC_BUF_SIZE`, `H264_MV_BUF_SIZE`, `QP_VALUE`, `MAX_GOP_SIZE`), enums for resolution and detected video standard, `struct tw5864_input`, `struct tw5864_h264_frame`, `struct tw5864_dev`, `tw_*` read/write/mask helper macros, public function prototypes.
- Dependencies: PCI/V4L2/vb2 headers and `tw5864-reg.h`.
- Integration role: shared ABI for core, video, H.264, and indirect-access helpers.
- Risks: many helper macros depend on a local variable literally named `dev`; `struct tw5864_input` stores live register shadows and partial bitstream state, so races matter around `slock`.
- Study notes: the design separates global encoder state (`tw5864_dev`) from per-input user-visible capture state (`tw5864_input`) while still sharing one hardware H.264 engine.

## `sources/bpf-next/drivers/media/pci/tw68/Kconfig`
- Purpose: build-time option for the TW68x V4L2 driver.
- Important symbols/config: `CONFIG_VIDEO_TW68`, tristate, depends on `VIDEO_DEV && PCI`, selects `VIDEOBUF2_DMA_SG`.
- Dependencies: V4L2, PCI, vb2 scatter-gather support.
- Integration role: enables the `tw68` module build.
- Risks: none visible.
- Study notes: module name is `tw68`.

## `sources/bpf-next/drivers/media/pci/tw68/Makefile`
- Purpose: object list for the TW68 module.
- Important symbols/config: `tw68-objs := tw68-core.o tw68-video.o tw68-risc.o`; `obj-$(CONFIG_VIDEO_TW68) += tw68.o`.
- Dependencies: `CONFIG_VIDEO_TW68`.
- Integration role: shows clear split between PCI/core, V4L2 capture path, and DMA-RISC program generation.
- Risks: none visible.
- Study notes: no dedicated audio object in this subset.

## `sources/bpf-next/drivers/media/pci/tw68/tw68-core.c`
- Purpose: PCI probe/remove, low-level hardware init/reset, IRQ dispatch, and suspend/resume for TW68xx capture chips.
- Important symbols/config: module params `latency`, `video_nr[]`, `card[]`; PCI ID table; hardware init `tw68_hw_init1`; ISR `tw68_irq`; probe/remove (`tw68_initdev`, `tw68_finidev`); PM callbacks `tw68_suspend`, `tw68_resume`.
- Dependencies: V4L2 device registration, manual PCI/MMIO resource management, MMIO helpers from `tw68.h`, video-path init/IRQ helpers from `tw68-video.c`.
- Integration role: identifies chip variant, configures base decoder registers, initializes GPIO/mux defaults, brings up V4L2 controls/video node, and routes board-specific video interrupts to `tw68_irq_video_done`.
- Risks: resume path unconditionally dereferences `dev->active.next` and assumes a queued buffer exists; resource management is mixed devm/manual; many “manufacturer reset value” writes are open-coded and not validated against runtime card variants.
- Study notes: init is two-stage: `tw68_hw_init1` sets chip defaults and control structures, then `tw68_video_init2` registers the video queue/device and interrupts are enabled.

## `sources/bpf-next/drivers/media/pci/tw68/tw68-reg.h`
- Purpose: TW68xx register offsets, interrupt bits, DMA/RISC opcodes, video standard constants, and pixel-format constants.
- Important symbols/config: PCI/MMIO register offsets (`TW68_*`), interrupt bits (`TW68_DMAPI`, `TW68_FFOF`, etc.), RISC opcodes (`RISC_JUMP`, `RISC_LINESTART`, `RISC_INLINE`), standard IDs (`VideoFormat*`), and output format bits (`ColorFormat*`).
- Dependencies: included by all TW68 sources through `tw68.h`.
- Integration role: hardware contract for init, scaling, DMA engine setup, and buffer-RISC programming.
- Risks: comments are sparse compared with TW5864, so understanding register semantics depends more on driver code.
- Study notes: the RISC instruction encodings here are central to `tw68-risc.c`; format bits are consumed when arming DMA in `tw68_video_start_dma`.

## `sources/bpf-next/drivers/media/pci/tw68/tw68-risc.c`
- Purpose: builds per-buffer DMA “RISC” programs that describe how captured video lines are written into scatter-gather memory.
- Important symbols/config: `tw68_risc_field` emits field-specific sync and line write instructions; public `tw68_risc_buffer` allocates coherent instruction memory, builds top/bottom-field programs, and stores the final jump slot in `buf->jmp`.
- Dependencies: scatterlist DMA metadata, coherent DMA allocation, RISC opcode definitions from `tw68-reg.h`, `struct tw68_buf` from `tw68.h`.
- Integration role: called from `tw68_buf_prepare` to produce the hardware program consumed by the TW68 DMA engine for each vb2 buffer.
- Risks: assumes a valid/enough-long SG chain and does not null-check `sg_next`; uses `BUG_ON` for overflow, which turns mis-sizing into a kernel crash rather than a recoverable error.
- Study notes: the chaining model is important: each buffer ends with a jump, and later queueing patches the previous buffer’s final jump to point at the new buffer.

## `sources/bpf-next/drivers/media/pci/tw68/tw68-video.c`
- Purpose: V4L2 capture implementation for TW68, including format negotiation, norm handling, scaling/cropping register programming, vb2 queue ops, and interrupt-driven buffer completion.
- Important symbols/config: format table `formats[]`; TV norm table `tvnorms[]`; scaling helper `tw68_set_scale`; DMA start `tw68_video_start_dma`; queue ops (`tw68_queue_setup`, `tw68_buf_prepare`, `tw68_buf_queue`, start/stop streaming); V4L2 controls and ioctls; exported helpers `tw68_set_tvnorm_hw`, `tw68_video_init1/2`, `tw68_irq_video_done`.
- Dependencies: vb2 DMA-SG, V4L2 controls/ioctls/events, RISC builder from `tw68-risc.c`, MMIO register helpers and tables from `tw68.h`.
- Integration role: owns the `/dev/video` node, translates user formats/fields into hardware scaler/DMA settings, prepares RISC programs per buffer, and completes buffers on `TW68_DMAPI`.
- Risks: `tw68_buf_prepare` allocates a new coherent RISC program every prepare without visibly freeing an earlier one first, so repeated prepares on the same buffer would leak until `buf_finish`; `tw68_start_streaming` assumes `dev->active` is non-empty; many `tw68_tvnorm` fields are defined but only the `format` bit is applied in `tw68_set_tvnorm_hw`, so most norm-specific tuning is unused in the visible subset.
- Study notes: scaling is computed from active region and delay values in `tvnorms[]`, with special handling for interlaced-vs-single-field height. Buffer completion is simple: on `DMAPI`, remove head of active list, timestamp, sequence, and mark done.

## `sources/bpf-next/drivers/media/pci/tw68/tw68.h`
- Purpose: common TW68 driver header with state structures, constants, and MMIO helper macros.
- Important symbols/config: `UNSET`, `TW68_NORMS`, interrupt-mask aggregates (`TW68_VID_INTS`, `TW68_VID_INTSX`, `TW68_I2C_INTS`), enums for decoder type, `struct tw68_tvnorm`, `struct tw68_format`, `struct tw68_buf`, `struct tw68_dev`, and `tw_*` MMIO macros.
- Dependencies: PCI/V4L2/vb2 DMA-SG headers and `tw68-reg.h`.
- Integration role: shared ABI across the core/video/RISC files.
- Risks: helper macros again rely on a local symbol named `dev`; `struct tw68_dev` stores live capture parameters globally, so format/norm/input state is single-instance per device.
- Study notes: `tw68_buf` carries both vb2 metadata and the coherent RISC program state (`cpu`, `jmp`, `dma`), which is the bridge between vb2 and hardware DMA.

## `sources/bpf-next/drivers/media/pci/tw686x/Kconfig`
- Purpose: build-time option for TW686x video/audio capture cards.
- Important symbols/config: `CONFIG_VIDEO_TW686X`, tristate, depends on `PCI && VIDEO_DEV && SND`, selects `VIDEOBUF2_VMALLOC`, `VIDEOBUF2_DMA_CONTIG`, `VIDEOBUF2_DMA_SG`, and `SND_PCM`.
- Dependencies: PCI, V4L2, ALSA PCM, multiple vb2 memory backends.
- Integration role: enables the composite video+audio `tw686x` module.
- Risks: broad memory-backend selection suggests multiple DMA modes/configurations that are defined elsewhere.
- Study notes: help text documents supported chips and that some variants are untested.

## `sources/bpf-next/drivers/media/pci/tw686x/Makefile`
- Purpose: object composition for the TW686x module.
- Important symbols/config: `tw686x-objs := tw686x-core.o tw686x-video.o tw686x-audio.o`; `obj-$(CONFIG_VIDEO_TW686X) += tw686x.o`.
- Dependencies: `CONFIG_VIDEO_TW686X`.
- Integration role: confirms this driver is split across PCI core, video, and audio subsystems.
- Risks: none visible.
- Study notes: the visible subset here is only the audio implementation.

## `sources/bpf-next/drivers/media/pci/tw686x/tw686x-audio.c`
- Purpose: ALSA PCM capture support for TW686x audio channels, including DMA buffer rotation, PCM ops, and audio IRQ completion.
- Important symbols/config: `AUDIO_CHANNEL_OFFSET`; IRQ handler `tw686x_audio_irq`; ALSA hardware caps `tw686x_capture_hw`; PCM ops (`tw686x_pcm_open/close/prepare/trigger/pointer`); DMA allocation helpers; public init/free entry points `tw686x_audio_init`, `tw686x_audio_free`.
- Dependencies: ALSA core/PCM APIs, TW686x register helpers/macros (`reg_read`, `reg_write`, `ADMA_*`, `AUDIO_CONTROL*`), per-device/channel structs from `tw686x.h`, DMA mode constants and helper functions not shown in this subset.
- Integration role: exposes one mono capture substream per hardware channel, manages ping/pong DMA buffers, and advances ALSA periods from device IRQs.
- Risks: audio parameters are global to the device (`dev->audio_rate`, `dev->period_size`), so per-channel streams cannot choose independent settings; `dev->audio_enabled` is a single global flag, and stop/start paths toggle it without visible refcounting across channels; memcpy DMA mode does a `memcpy` in IRQ context for each completed period.
- Study notes: in non-memcpy mode, ALSA runtime buffers are DMA targets directly and IRQ code just reprograms the next period address; in memcpy mode, the driver allocates coherent ping/pong buffers and copies completed periods into ALSA memory before calling `snd_pcm_period_elapsed()`.
