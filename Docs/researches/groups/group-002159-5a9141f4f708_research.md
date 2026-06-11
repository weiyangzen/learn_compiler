## `sources/bpf-next/drivers/media/pci/cx18/cx18-queue.c`
- Purpose: implements the cx18 stream buffer/MDL queue lifecycle, including allocation, free/idle/busy/full queue movement, DMA sync, firmware-facing MDL setup, and endian post-processing.
- Important symbols: `cx18_buf_swap()` swaps 32-bit words in-place; `cx18_queue_init()`, `_cx18_enqueue()`, and `cx18_dequeue()` maintain queue list/depth/`bytesused`; `cx18_queue_get_mdl()` matches a firmware-completed MDL by `id` in `q_busy` and recovers skipped MDLs; `cx18_load_queues()` programs `cx->scb->cpu_mdl[]`; `cx18_stream_alloc()` allocates MDLs, CPU buffers, and DMA mappings.
- Dependencies: uses Linux list/spinlock/atomic/DMA APIs, stream metadata from `struct cx18_stream`, SCB layout from `cx18-scb.h`, MMIO helpers from `cx18-io.h`, and stream type constants from `cx18-streams.h`.
- Integration role: this is the bridge between host memory management and encoder firmware transfer descriptors. `cx18_streams.c` starts capture, then these helpers populate SCB MDL entries and recycle descriptors as firmware completes them.
- Risks: `cx18_buf_swap()` assumes `bytesused` is 4-byte aligned; `cx18_queue_flush()` increments destination depth per moved MDL then reinitializes source queue wholesale, so correctness depends on caller serialization; `cx18_queue_get_mdl()` relies on single-threaded work-handler ordering rather than multi-queue locking; `cx18_load_queues()` deliberately lies about the last buffer length for partial MDLs, so firmware assumptions are part of the ABI.
- Study notes: trace the normal path `cx18_stream_alloc()` -> `cx18_load_queues()` -> `_cx18_stream_put_mdl_fw()` in `cx18-streams.c` -> firmware completion -> `cx18_queue_get_mdl()` -> consumer requeue/free.

## `sources/bpf-next/drivers/media/pci/cx18/cx18-queue.h`
- Purpose: publishes the queue/MDL/buffer utility API and fast-path inline helpers for DMA sync, byte swapping, and FIFO/LIFO enqueue variants.
- Important symbols: `CX18_DMA_UNMAPPED`; `cx18_buf_sync_for_cpu()`/`cx18_buf_sync_for_device()`; `cx18_mdl_sync_for_device()` and `cx18_mdl_swap()` choose single-buffer fast paths vs multi-buffer helpers; `cx18_enqueue()` and `cx18_push()` wrap `_cx18_enqueue()` with FIFO/LIFO semantics.
- Dependencies: requires `struct cx18_stream`, `struct cx18_buffer`, `struct cx18_mdl`, and Linux list/DMA primitives from included driver headers.
- Integration role: central header used by stream/VBI code so buffer ownership changes and DMA cache maintenance stay consistent across call sites.
- Risks: the single-buffer special cases optimize common paths but duplicate semantics; any future MDL invariant change has to keep header inline logic and `.c` helpers aligned.
- Study notes: the singular-list fast paths explain why queue code often treats one-buffer MDLs as the default case.

## `sources/bpf-next/drivers/media/pci/cx18/cx18-scb.c`
- Purpose: initializes the System Control Block area shared with cx18 firmware.
- Important symbols: `cx18_init_scb()` zeros the reserved SCB region, writes all inter-processor IRQ and ACK bitmasks, stores mailbox offsets using `offsetof(struct cx18_scb, ...)`, sets `ipc_offset`, and marks `epu_state` ready.
- Dependencies: uses MMIO helpers `cx18_setup_page`, `cx18_memset_io`, `cx18_writel`; depends on the exact `struct cx18_scb` layout and IRQ constants from `cx18-scb.h`.
- Integration role: establishes the firmware-visible ABI for mailbox locations and interrupt routing before higher-level capture/queue code starts using `cx->scb`.
- Risks: this code is layout-sensitive. Any `struct cx18_scb` change without matching firmware expectations breaks mailbox discovery and IRQ handshakes.
- Study notes: the repeated writes are not boilerplate; they encode the CPU/APU/HPU/PPU/EPU communication matrix and are effectively firmware contract data.

## `sources/bpf-next/drivers/media/pci/cx18/cx18-scb.h`
- Purpose: defines the cx18 firmware shared-memory ABI: interrupt bit assignments, SCB reserved address range, MDL entry format, and the full `struct cx18_scb` memory layout.
- Important symbols: `IRQ_*` constants split SW1 vs SW2 semantics; `SCB_OFFSET` and `SCB_RESERVED_SIZE`; `struct cx18_mdl_ent` with `{ paddr, length }`; `struct cx18_scb` containing processor state blocks, mailbox objects, `cpu_mdl_ack`, and trailing flexible array `cpu_mdl[]`.
- Dependencies: includes `cx18-mailbox.h` for mailbox and MDL-ack types and relies on `CX18_MAX_STREAMS`/`CX18_MAX_MDL_ACKS`.
- Integration role: consumed by queue code to populate `cpu_mdl[]`, by SCB init to write offsets, and by firmware command paths that exchange mailbox/MDL data with the encoder cores.
- Risks: this is binary-layout-critical code. Padding, packing, field reordering, or constant drift would silently corrupt host/firmware interoperability.
- Study notes: the flexible array tail makes SCB both control structure and MDL table container; queue allocation code checks `SCB_RESERVED_SIZE` before consuming that space.

## `sources/bpf-next/drivers/media/pci/cx18/cx18-streams.c`
- Purpose: owns cx18 stream object setup, V4L2/vb2 registration, stream start/stop, firmware task creation, MDL queue loading, and VBI/YUV special configuration.
- Important symbols: `cx18_stream_info[]` maps stream types to name/device caps/DMA mode; vb2 callbacks `cx18_queue_setup`, `cx18_buf_prepare`, `cx18_start_streaming`, `cx18_stop_streaming`; `cx18_stream_init()` initializes queues/work/timers and YUV vb2 queue; `cx18_start_v4l2_encode_stream()` creates firmware tasks, configures channel type/encoder params, sets MDL ACK pointers, and starts capture; `cx18_stop_v4l2_encode_stream()` releases MDLs and destroys the task.
- Dependencies: V4L2/vb2 core, cx18 mailbox/API helpers, queue helpers, SCB layout, DVB registration, subdev VBI routing, and cx2341x control handler setup.
- Integration role: this is the orchestration layer between user-facing devices and low-level queue/firmware mechanics. Queue code provides descriptors; SCB provides shared memory; stream code decides when and how each stream is exposed and activated.
- Risks: start/stop sequencing is state-heavy and spread across bitflags, atomics, timers, and firmware calls; TS capture is treated specially and skips much of the analog setup; several behaviors depend on firmware quirks documented only in comments, such as VBI line counts and VFC mode toggling.
- Study notes: follow `cx18_streams_setup()`/`cx18_streams_register()` for device lifetime, then `cx18_start_v4l2_encode_stream()` for runtime behavior. The YUV path is distinct because it uses vb2 streaming buffers instead of only the MDL read path.

## `sources/bpf-next/drivers/media/pci/cx18/cx18-streams.h`
- Purpose: exports stream lifecycle and handle lookup APIs plus inline helpers for stream-enabled checks and deferred firmware queue loading.
- Important symbols: `CX18_ENC_STREAM_TYPE_IDX_FW_MDL_MIN`; `cx18_stream_enabled()` encodes whether a stream is operational based on video device, DVB enablement, or IDX buffer config; `cx18_stream_load_fw_queue()` schedules work; `cx18_stream_put_mdl_fw()` requeues a returned MDL and kicks the worker.
- Dependencies: uses `struct cx18_stream`, workqueues, and queue helpers.
- Integration role: lightweight control surface used across the cx18 driver to test stream availability and push MDLs back toward firmware asynchronously.
- Risks: `cx18_stream_enabled()` mixes three enablement models; callers must understand that IDX is special and not backed by a `video_dev`.
- Study notes: deferred queue loading via workqueue avoids directly feeding firmware from every call site.

## `sources/bpf-next/drivers/media/pci/cx18/cx18-vbi.c`
- Purpose: post-processes captured VBI data, either compressing raw VBI lines or decoding sliced VBI and optionally re-encoding it into MPEG private data.
- Important symbols: `copy_vbi_data()` builds an MPEG pack/private-stream payload with line masks and PTS; `compress_raw_buf()` strips SAV codes and padding; `compress_sliced_buf()` scans for EAV markers and asks the A/V subdevice to decode each VBI line; `_cx18_process_vbi_data()` swaps endianness, interprets the cx23418 VBI header, and rewrites buffer contents; `cx18_process_vbi_data()` applies this per-buffer across an MDL and adjusts `mdl->bytesused`.
- Dependencies: queue buffer swap helpers, V4L2 sliced VBI structs/subdev decode ops, and `cx->vbi` state maintained elsewhere.
- Integration role: sits after firmware DMA completion but before userspace consumption, normalizing firmware-specific raw payloads into Linux VBI representations and optional MPEG insertion data.
- Risks: `compress_raw_buf()` explicitly ignores the input `size`; comments note a “big assumption” that each buffer in the MDL holds one complete VBI frame ending at buffer end; magic header interpretation depends on swapped-endian semantics.
- Study notes: the code is half parser, half format translator. The internal buffer contents are rewritten in place, so studying `buf->bytesused` changes is key.

## `sources/bpf-next/drivers/media/pci/cx18/cx18-vbi.h`
- Purpose: publishes the VBI processing entry point and a line-usage helper declaration.
- Important symbols: `cx18_process_vbi_data()` and `cx18_used_line()`.
- Dependencies: relies on cx18 core/VBI state types.
- Integration role: small API boundary between stream completion handling and VBI-specific payload rewriting.
- Risks: `cx18_used_line()` is declared but not shown here, so consumers depend on functionality outside this subset.
- Study notes: the visible implementation only processes VBI when `streamtype == CX18_ENC_STREAM_TYPE_VBI`.

## `sources/bpf-next/drivers/media/pci/cx18/cx18-version.h`
- Purpose: centralizes the cx18 driver name and version string.
- Important symbols: `CX18_DRIVER_NAME` and `CX18_VERSION`.
- Dependencies: none beyond include guards.
- Integration role: compile-time identity metadata for logs/module/version reporting elsewhere in the driver.
- Risks: version is manual string data, so it can drift from tree state if not maintained.
- Study notes: no runtime logic here.

## `sources/bpf-next/drivers/media/pci/cx18/cx18-video.c`
- Purpose: applies the currently selected cx18 video input routing to the A/V subdevice.
- Important symbols: `cx18_video_set_io()` reads `cx->active_input` and calls `v4l2_subdev_call(..., video, s_routing, ...)` with the board-specific input map.
- Dependencies: depends on `cx->card->video_inputs[]`, `cx->sd_av`, and V4L2 subdevice routing support.
- Integration role: thin adapter from cx18 board/input state to subdevice hardware mux programming.
- Risks: assumes `active_input` indexes a valid board input entry and that the subdevice accepts the routing tuple.
- Study notes: all actual routing policy lives in card configuration, not here.

## `sources/bpf-next/drivers/media/pci/cx18/cx18-video.h`
- Purpose: declares the video-routing helper.
- Important symbols: `cx18_video_set_io(struct cx18 *cx)`.
- Dependencies: requires `struct cx18`.
- Integration role: public header for the tiny video-input control surface.
- Risks: none visible.
- Study notes: included for separation, not complexity.

## `sources/bpf-next/drivers/media/pci/cx18/cx23418.h`
- Purpose: defines the cx23418 firmware command protocol, capture channel constants, mailbox/DE commands, and firmware error codes.
- Important symbols: `CX18_CREATE_TASK`, `CX18_DESTROY_TASK`, `CX18_CPU_CAPTURE_*`, `CX18_CPU_SET_*`, `CX18_CPU_DE_*`, `CAPTURE_CHANNEL_TYPE_*`, command masks for CPU/APU/EPU, and `CXERR_*` result codes.
- Dependencies: includes `media/drv-intf/cx2341x.h` for mailbox sizing and related encoder API types.
- Integration role: this header is the symbolic ABI between driver and firmware. `cx18-streams.c` uses it heavily to create tasks, set channel type, configure VBI/VFC/audio/video, and manage MDLs.
- Risks: these constants must match firmware exactly. The code comments are part of the protocol documentation; misuse of input/output positions or command masks would produce opaque firmware failures.
- Study notes: distinguish generic task-management commands from `CPU_CMD_MASK_CAPTURE` control and `CPU_CMD_MASK_DE` DMA-descriptor exchange commands.

## `sources/bpf-next/drivers/media/pci/cx23885/Kconfig`
- Purpose: defines build-time configuration for the cx23885 PCIe bridge driver and the optional Altera CI helper.
- Important symbols: `config VIDEO_CX23885` with `depends on` media/PCI/I2C/input/sound stacks and many `select` lines for subdrivers; `config MEDIA_ALTERA_CI` gated on `VIDEO_CX23885 && DVB_CORE`.
- Dependencies: selects videobuf2 DVB/DMA-SG, cx25840, cx2341x, tuner/front-end drivers, and optional CI FPGA support.
- Integration role: determines which code in this subset is reachable, especially CI stubs in `altera-ci.h` and encoder/AV/audio pieces in the main cx23885 module.
- Risks: aggressive `select` use can pull in many media dependencies; runtime feature expectations depend heavily on Kconfig reachability.
- Study notes: `MEDIA_ALTERA_CI` is optional even when `VIDEO_CX23885` is enabled.

## `sources/bpf-next/drivers/media/pci/cx23885/Makefile`
- Purpose: declares object composition for the `cx23885` module and optional `altera-ci` module.
- Important symbols: `cx23885-objs := ...` includes encoder, DVB, AV, IR, CI support files; `obj-$(CONFIG_VIDEO_CX23885)` and `obj-$(CONFIG_MEDIA_ALTERA_CI)` control linkage; `ccflags-y` adds tuner and frontend include paths.
- Dependencies: build depends on the Kconfig symbols above and on source files outside this prompt.
- Integration role: establishes which compilation units form the bridge driver versus the standalone CI module.
- Risks: include-path additions indicate cross-directory header coupling; changing file membership here changes module boundaries and exported symbol requirements.
- Study notes: `altera-ci.o` is separate, while `cimax2.o` is linked into `cx23885.o`.

## `sources/bpf-next/drivers/media/pci/cx23885/altera-ci.c`
- Purpose: implements NetUP FPGA-based Common Interface support plus hardware PID filtering for cx23885-based DVB cards.
- Important symbols: `struct fpga_internal` shares FPGA state between up to two CIs and two PID filters; inode-style global list management via `find_inode()`/`append_internal()`/`remove_inode()`; CAM access path `altera_ci_op_cam()`; workqueue IRQ/status handling in `netup_read_ci_status()` and `altera_ci_irq()`; PID filter interception in `altera_pid_feed_control()` and `altera_toggle_fullts_streaming()`; public entry points `altera_ci_init()`, `altera_ci_release()`, and `altera_ci_tuner_reset()`.
- Dependencies: `dvb_ca_en50221`, `dvb_demux`, workqueues, mutexes, module params, and a board-provided `fpga_rw()` callback supplied through `struct altera_ci_config`.
- Integration role: this is an external CI helper module used by specific cx23885 boards. It multiplexes FPGA register access, exports CAM operations to DVB CA core, and hijacks demux feed callbacks to push PID filtering into hardware.
- Risks: shared global linked-list lifetime is subtle; release paths can free `internal` from CI and filter sides; error handling in `altera_hw_filt_init()`/`altera_ci_init()` can free `inter` after partial insertion; feed interception assumes `find_dinode()` always succeeds; slot numbering is 1-based at API edges but stored as 0-based internally.
- Study notes: understand the design as “one FPGA, up to two CI slots, up to two demux PID filter hooks”. The mutex only protects register transactions, not global list lifetime.

## `sources/bpf-next/drivers/media/pci/cx23885/altera-ci.h`
- Purpose: defines FPGA GPIO bit masks, the CI configuration callback struct, and build-dependent prototypes/stubs.
- Important symbols: `ALT_*` bit masks, `struct altera_ci_config { dev, adapter, demux, fpga_rw }`, real declarations under `IS_REACHABLE(CONFIG_MEDIA_ALTERA_CI)`, and warning stubs otherwise.
- Dependencies: DVB demux types and Kconfig reachability.
- Integration role: header used by board setup code to wire cx23885-specific low-level GPIO access into the generic Altera CI implementation.
- Risks: stubbed no-op behavior when disabled can mask missing CI support unless callers check runtime effects carefully.
- Study notes: this header formalizes the narrow hardware abstraction boundary for `altera-ci.c`.

## `sources/bpf-next/drivers/media/pci/cx23885/cimax2.c`
- Purpose: implements CI support for NetUP Dual DVB-S2 CI cards using a CIMax2 device accessed through I2C plus cx23885 GPIO/MC417 bus cycles.
- Important symbols: `struct netup_ci_state` stores CA state, I2C adapter/address, IRQ mode, and workqueue; `netup_read_i2c()`/`netup_write_i2c()` wrap small register transfers; `netup_ci_op_cam()` performs CAM memory/control reads and writes by programming CIMax mode over I2C and then toggling MC417 GPIO lines; `netup_read_ci_status()` handles FR/DA IRQ plus slower presence polling; public lifecycle and IRQ entry points are `netup_ci_init()`, `netup_ci_exit()`, and `netup_ci_slot_status()`.
- Dependencies: `dvb_ca_en50221`, I2C core, cx23885 register helpers/macros, workqueues, and board port structures.
- Integration role: board-specific CAM implementation for a different CI hardware path than `altera-ci.c`. It plugs directly into cx23885 TS ports and DVB CA APIs.
- Risks: mixed I2C-plus-GPIO protocol is timing-sensitive; `netup_ci_get_mem()` busy-waits on ACK for only 1 ms; `netup_ci_op_cam()` caches `current_ci_flag`, so stale mode state would break accesses if external actors reprogram the chip; status work mixes fast IRQ servicing and deferred presence detection.
- Study notes: compare this with `altera-ci.c`: both expose `dvb_ca_en50221`, but this one is card-specific and not split into a standalone module.

## `sources/bpf-next/drivers/media/pci/cx23885/cimax2.h`
- Purpose: exports the NetUP CIMax2 CI API used by cx23885 board/port code.
- Important symbols: declarations for CAM read/write ops, slot control/status, `netup_ci_init()`, and `netup_ci_exit()`.
- Dependencies: `dvb_ca_en50221` and cx23885 device/port types.
- Integration role: driver-internal public surface for the CIMax2-backed CI path.
- Risks: none beyond dependence on matching `cimax2.c` semantics.
- Study notes: unlike `altera-ci.h`, there are no Kconfig stubs here because `cimax2.o` is built into the main module.

## `sources/bpf-next/drivers/media/pci/cx23885/cx23885-417.c`
- Purpose: supports cx23417-based hardware MPEG encoding behind the cx23885 host interface, including firmware loading, mailbox/API transport, VB2 capture setup, and V4L2 MPEG device registration.
- Important symbols: module params `mpegbufs`, `mpeglines`, `mpeglinesize`; MC417 register and bus protocol helpers `mc417_*`; firmware mailbox transport `cx23885_mbox_func()` and `cx23885_api_cmd()`; firmware loading/discovery via `cx23885_load_firmware()` and `cx23885_find_mailbox()`; encoder initialization in `cx23885_initialize_codec()`; VB2 ops `cx23885_qops`; device registration in `cx23885_417_register()`.
- Dependencies: cx23885 register access, VB2 DMA-SG, V4L2 ioctl/file ops, firmware loader, cx2341x control API, and card/input helpers elsewhere in the driver.
- Integration role: provides the analog MPEG encoder path for boards whose `portb` is `CX23885_MPEG_ENCODER`, sitting alongside DVB and analog bridge functionality in the same chip family.
- Risks: firmware upload logic depends on exact image size/magic/checksum and raw MC417 memory writes; mailbox synchronization uses polling and a small timeout; comments in `mc417_register_read()` question bus transition correctness; many register addresses are hard-coded firmware/ASIC ABI values.
- Study notes: the architectural flow is host MC417 bus -> cx23417 firmware mailbox -> cx2341x encoder API. The VB2 queue starts DMA only after firmware capture is started.

## `sources/bpf-next/drivers/media/pci/cx23885/cx23885-alsa.c`
- Purpose: implements ALSA PCM capture for cx23885 analog audio using SRAM/RISC DMA into a vmalloc-backed scatterlist buffer.
- Important symbols: module params `disable_analog_audio` and `audio_debug`; DMA helpers `cx23885_alsa_dma_init/map/unmap/free`; board-facing DMA control `cx23885_start_audio_dma()`/`cx23885_stop_audio_dma()`; IRQ handler `cx23885_audio_irq()`; ALSA callbacks `snd_cx23885_*`; registration hooks `cx23885_audio_register()` and `cx23885_audio_unregister()`.
- Dependencies: ALSA core/PCM APIs, cx23885 SRAM/RISC helpers, DMA mapping, vmalloc/page conversion, and chip interrupt register definitions.
- Integration role: independent capture path for analog audio, separate from MPEG encoder and DVB paths, but sharing cx23885 DMA and IRQ infrastructure.
- Risks: uses vmalloc plus SG DMA, so buffer lifetime and mapping correctness matter; `snd_cx23885_hw_params()` assumes power-of-two period count; IRQ error handling mostly logs/resets and may not recover more complex faults; `cx23885_audio_unregister()` assumes `dev->audio_dev` is valid.
- Study notes: the hardware forces unusual period sizing constraints because the FIFO wants exactly four lines per period.

## `sources/bpf-next/drivers/media/pci/cx23885/cx23885-av.c`
- Purpose: services deferred A/V-core-related interrupts.
- Important symbols: `cx23885_av_work_handler()` calls the cx25840 subdevice ISR, falls back to clearing Flatiron ADC interrupt flags if unhandled, then reenables `PCI_MSK_AV_CORE`.
- Dependencies: workqueues, cx25840 subdevice, Flatiron register helpers, and cx23885 IRQ enable helper.
- Integration role: lightweight interrupt bottom-half for boards using the AV core and related IR/audio paths.
- Risks: fallback behavior assumes an unhandled AV-core interrupt probably belongs to Flatiron; typo-level code issues are minor, but interrupt attribution is heuristic.
- Study notes: this file is intentionally small because most device-specific ISR logic lives in subdevices.

## `sources/bpf-next/drivers/media/pci/cx23885/cx23885-av.h`
- Purpose: declares the AV-core work handler.
- Important symbols: `cx23885_av_work_handler(struct work_struct *work)`.
- Dependencies: workqueue types.
- Integration role: internal header for deferred AV interrupt handling.
- Risks: none visible.
- Study notes: pure declaration file.

## `sources/bpf-next/drivers/media/pci/cx23885/cx23885-cards.c`
- Purpose: central board database and per-board initialization logic for cx23885-family cards, covering board IDs, EEPROM interpretation, GPIO/reset sequencing, TS-port wiring, AV-core attachment, CI/JTAG setup, tuner reset callbacks, and IR initialization.
- Important symbols: `cx23885_boards[]` board capability table; `cx23885_subids[]` PCI subsystem ID map; EEPROM helpers `hauppauge_eeprom()` and `viewcast_eeprom()`; `cx23885_gpio_setup()` with large per-board reset sequences; `cx23885_card_setup()` with TS-port defaults, AV-core probing, and NetUP FPGA firmware/JTAG init; `cx23885_ir_init()`/`cx23885_ir_fini()`; `cx23885_tuner_callback()`.
- Dependencies: extensive coupling to V4L2 subdevices, tuner/front-end modules, firmware loader, Altera/NetUP helpers, CI helpers, IR helpers, and many board-specific constants/macros.
- Integration role: this is the policy hub that turns generic cx23885 silicon support into specific product support. Almost every other source file depends indirectly on board decisions made here.
- Risks: extremely configuration-dense and hardware-specific; many GPIO sequences use hard-coded magic values and timings; feature enablement depends on both board IDs and module params like `enable_885_ir` and `netup_card_rev`; misidentification of board/subdevice data can drive the wrong reset or bus mode sequence.
- Study notes: read this in layers: static board metadata, PCI ID mapping, low-level reset/GPIO handling, then `cx23885_card_setup()` for runtime composition. This file is the best map of which parts of the rest of the driver are active on which hardware.
