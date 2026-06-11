## `sources/bpf-next/drivers/media/pci/ivtv/ivtv-ioctl.c`
- Purpose: central V4L2 ioctl implementation for ivtv capture, decode, VBI, overlay, audio/video routing, tuner control, and custom decoder ioctls.
- Important symbols: VBI helpers `ivtv_service2vbi`, `ivtv_expand_service_set`, `ivtv_get_service_set`; playback control `ivtv_set_speed`, `ivtv_validate_speed`, `ivtv_video_command`; format handlers `ivtv_g/s/try_fmt_*`; selection handlers `ivtv_s_selection`/`ivtv_g_selection`; stream/standard helpers `ivtv_do_s_input`, `ivtv_do_s_frequency`, `ivtv_s_std_enc`, `ivtv_s_std_dec`; ioctl table `ivtv_ioctl_ops`.
- Dependencies: heavy coupling to firmware mailbox calls (`ivtv_vapi`, `ivtv_api`), stream start/stop helpers, queue/DMA wait paths, V4L2 subdev calls, YUV/VBI/OSD support, and card routing/audio helpers.
- Integration role: exposes the userspace ABI for nearly all ivtv functionality and translates V4L2 semantics into firmware commands and driver state updates.
- Risks: many paths depend on exact firmware behavior and shared state flags; speed changes temporarily drop `serialize_lock` and wait on DMA completion; several hardware-specific magic values and mode restrictions are embedded; `ivtv_s_selection` repeats one validation block, suggesting historical churn and easy-to-miss maintenance issues.
- Study notes: read alongside `ivtv-streams.c`, `ivtv-irq.c`, `ivtv-vbi.c`, and `ivtv-yuv.c`; the custom ioctls `IVTV_IOC_DMA_FRAME` and `IVTV_IOC_PASSTHROUGH_MODE` are the nonstandard entry points worth tracing end-to-end.

## `sources/bpf-next/drivers/media/pci/ivtv/ivtv-ioctl.h`
- Purpose: public prototypes for ioctl-related helpers shared across ivtv modules.
- Important symbols: exported helpers for VBI service conversion, OSD alpha programming, playback speed, standard switching, input/frequency setters, and `ivtv_set_funcs`.
- Dependencies: requires `struct ivtv`, `struct ivtv_stream`, `struct video_device`, and V4L2 format types from included driver headers.
- Integration role: small interface layer tying ioctl code to streams, VBI, and other subsystems.
- Risks: no comments on locking/ownership expectations, so callers must know state rules from implementations.
- Study notes: useful as a map of the ioctl helpers that other ivtv files depend on.

## `sources/bpf-next/drivers/media/pci/ivtv/ivtv-irq.c`
- Purpose: interrupt handler and deferred work path for encoder/decoder DMA, PIO fallback, PCM forwarding, VBI reinsertion, YUV vsync-driven updates, and DMA timeout recovery.
- Important symbols: `ivtv_irq_handler`, `ivtv_irq_work_handler`, `stream_enc_dma_append`, `dma_post`, `ivtv_dma_stream_dec_prepare`, `ivtv_irq_dma_read`, `ivtv_irq_enc_dma_complete`, `ivtv_irq_dma_err`, `ivtv_irq_dec_data_req`, `ivtv_irq_vsync`, `ivtv_unfinished_dma`.
- Dependencies: queue primitives, mailbox register fetches, VBI and YUV processors, UDMA support, waitqueues, timers, and low-level register/memory access macros.
- Integration role: converts firmware/hardware interrupts into queue transitions, wakeups, V4L2 events, and subsequent DMA scheduling. It is the core runtime data pump for both capture and playback.
- Risks: dense state-machine logic with multiple flag domains (`i_flags`, `s_flags`), retry loops, direct register pokes, magic cookie resynchronization, and mixed DMA/PIO handling. Correctness depends on ordering under `dma_reg_lock` and on firmware mailbox contents matching expectations.
- Study notes: the encoder path builds SG lists from device offsets; decoder path schedules host-to-device transfers; vsync also drives YUV page flips and VBI passthrough updates, so it is more than a display event.

## `sources/bpf-next/drivers/media/pci/ivtv/ivtv-irq.h`
- Purpose: interrupt bit definitions and exported IRQ/DMA helper declarations.
- Important symbols: IRQ bit masks like `IVTV_IRQ_ENC_START_CAP`, `IVTV_IRQ_DMA_READ`, `IVTV_IRQ_DEC_VSYNC`; preset masks `IVTV_IRQ_MASK_INIT`, `IVTV_IRQ_MASK_CAPTURE`, `IVTV_IRQ_MASK_DECODE`.
- Dependencies: shared by stream startup, mailbox/event setup, and IRQ logic.
- Integration role: defines the ABI between firmware event notification, interrupt masking, and handler code.
- Risks: correctness depends on the bit assignments exactly matching hardware/firmware.
- Study notes: use this header while reading `ivtv-streams.c` to see which interrupts get enabled for each mode.

## `sources/bpf-next/drivers/media/pci/ivtv/ivtv-mailbox.c`
- Purpose: firmware mailbox transport for encoder, decoder, and OSD commands, including mailbox allocation, command caching, polling, timeout handling, and DMA-mailbox special cases.
- Important symbols: `api_info[]` command metadata table; `ivtv_api_call`, `ivtv_api`, `ivtv_vapi_result`, `ivtv_vapi`, `ivtv_api_get_data`, `ivtv_mailbox_cache_invalidate`.
- Dependencies: low-level MMIO mailbox structs in `ivtv-driver.h`; all higher-level subsystems use this layer for firmware control.
- Integration role: single command gateway from driver logic to cx2341x firmware, with per-command policy flags controlling wait behavior and caching.
- Risks: timeout policy is command-specific and partly heuristic; cache suppression can hide repeated writes for 30 minutes; DMA mailboxes bypass normal result waiting and aggressively clear/recover mailboxes on contention.
- Study notes: `api_info[]` is a high-value reference for understanding which firmware calls are expected to be synchronous, cached, high-volume, or unsafe to block on.

## `sources/bpf-next/drivers/media/pci/ivtv/ivtv-mailbox.h`
- Purpose: mailbox constants and function declarations.
- Important symbols: `IVTV_MBOX_DMA_END`, `IVTV_MBOX_DMA`, plus prototypes for mailbox calls and cache invalidation.
- Dependencies: used by IRQ code to read DMA mailbox slots directly and by all control paths to issue firmware commands.
- Integration role: thin shared interface for the mailbox subsystem.
- Risks: mailbox indices are magic constants tied to firmware layout.
- Study notes: small header, but the `DMA`/`DMA_END` slot numbers matter in `ivtv-irq.c` and stream startup/shutdown code.

## `sources/bpf-next/drivers/media/pci/ivtv/ivtv-queue.c`
- Purpose: buffer queue utilities and stream buffer/SG allocation lifecycle.
- Important symbols: `ivtv_buf_copy_from_user`, `ivtv_buf_swap`, `ivtv_enqueue`, `ivtv_dequeue`, `ivtv_queue_move`, `ivtv_flush_queues`, `ivtv_stream_alloc`, `ivtv_stream_free`.
- Dependencies: per-stream spinlock, DMA mapping helpers, stream buffer sizing, and SG element types from core driver headers.
- Integration role: implements the free/full/io/predma/dma queue model that capture, playback, and IRQ code rely on.
- Risks: `ivtv_queue_move` has subtle behavior differences depending on source/destination and can steal whole DMA frames by `dma_xfer_cnt`; queue accounting correctness is critical for interrupt scheduling and userspace reads/writes.
- Study notes: understand `q_free`, `q_full`, `q_predma`, `q_dma`, and `q_io` before reading IRQ or file I/O paths.

## `sources/bpf-next/drivers/media/pci/ivtv/ivtv-queue.h`
- Purpose: queue/DMA inline helpers and queue/stream API declarations.
- Important symbols: `ivtv_use_pio`, `ivtv_use_dma`, sync helpers for buffer and SG memory, `IVTV_DMA_UNMAPPED`, `SLICED_VBI_PIO`.
- Dependencies: DMA direction and stream type fields supplied by stream setup.
- Integration role: centralizes policy for whether a stream uses PIO or DMA and how mapped buffers are synced.
- Risks: `SLICED_VBI_PIO` is compile-time hardcoded to `0`, so behavior changes require source edits rather than runtime configuration.
- Study notes: these inlines are referenced frequently in IRQ and stream code and explain why some streams are always PIO.

## `sources/bpf-next/drivers/media/pci/ivtv/ivtv-routing.c`
- Purpose: configure audio and video routing across board-specific muxers, decoders, GPIO logic, and video processing chips.
- Important symbols: `ivtv_audio_set_io`, `ivtv_video_set_io`.
- Dependencies: card descriptors (`itv->card`), subdev routing operations, and optional hardware blocks `M52790`, `MSP34XX`, `UPD64031A`, `UPD6408X`, GPIO.
- Integration role: applies the selected logical input/output from ioctl paths to the actual board wiring.
- Risks: board-specific routing is table-driven and hardware-conditional; wrong card metadata would misroute signals without protection here.
- Study notes: this file is small but important when tracing `VIDIOC_S_INPUT`, radio mode, and capture initialization behavior.

## `sources/bpf-next/drivers/media/pci/ivtv/ivtv-routing.h`
- Purpose: declarations for audio/video routing helpers.
- Important symbols: `ivtv_audio_set_io`, `ivtv_video_set_io`.
- Dependencies: `struct ivtv`.
- Integration role: shared interface used by ioctl and stream setup code when changing active source paths.
- Risks: none in the header itself.
- Study notes: acts as the glue between V4L2 input state and board-specific hardware routing.

## `sources/bpf-next/drivers/media/pci/ivtv/ivtv-streams.c`
- Purpose: stream device setup/registration and encoder/decoder/passthrough start-stop control.
- Important symbols: V4L2 fops tables; `ivtv_stream_info[]`; `ivtv_streams_setup`, `ivtv_streams_register`, `ivtv_streams_cleanup`; capture helpers `ivtv_start_v4l2_encode_stream`, `ivtv_stop_v4l2_encode_stream`; decode helpers `ivtv_start_v4l2_decode_stream`, `ivtv_stop_v4l2_decode_stream`; `ivtv_passthrough_mode`.
- Dependencies: queue allocation, mailbox commands, IRQ mask manipulation, VBI setup, firmware health checks, fileops, YUV support, and cx2341x control handler state.
- Integration role: owns stream object initialization and the transition from idle device state into active firmware capture/playback modes.
- Risks: startup/shutdown sequences are firmware-sensitive and interleave subdev streaming, IRQ masks, timers, atomic counters, and special passthrough cases. Misordered cleanup could strand busy flags or interrupts.
- Study notes: `ivtv_stream_info[]` is the compact map from internal stream type to V4L2 node, DMA direction, and capabilities; VBI setup logic here feeds directly into `ivtv-vbi.c`.

## `sources/bpf-next/drivers/media/pci/ivtv/ivtv-streams.h`
- Purpose: public interface for stream setup and run-state control.
- Important symbols: setup/register/cleanup functions plus encode/decode start-stop and passthrough helpers.
- Dependencies: `struct ivtv`, `struct ivtv_stream`.
- Integration role: exported contract used by ioctl/fileops and perhaps other ivtv modules.
- Risks: header exposes operations with significant side effects but no documented locking assumptions.
- Study notes: pairs naturally with `ivtv-streams.c` and is the control-plane surface above IRQ/queue layers.

## `sources/bpf-next/drivers/media/pci/ivtv/ivtv-udma.c`
- Purpose: user-buffer DMA mapping and scatter-gather preparation for decoder/OSD/YUV host-to-device transfers.
- Important symbols: `ivtv_udma_get_page_info`, `ivtv_udma_fill_sg_list`, `ivtv_udma_fill_sg_array`, `ivtv_udma_setup`, `ivtv_udma_unmap`, `ivtv_udma_alloc`, `ivtv_udma_prepare`, `ivtv_udma_start`.
- Dependencies: page pinning, bounce pages for highmem, DMA SG mapping, shared `itv->udma` state, and IRQ completion/wait handling elsewhere.
- Integration role: bridges userspace memory into hardware DMA descriptors; used by YUV frame ioctls and framebuffer DMA writes.
- Risks: pinned-page lifetime must match DMA completion precisely; highmem bounce copying adds complexity; single shared UDMA state implies serialization requirements.
- Study notes: setup builds SG descriptors with a split point for Y/UV planes, but generic `ivtv_udma_setup` also serves simpler linear destinations such as OSD writes.

## `sources/bpf-next/drivers/media/pci/ivtv/ivtv-udma.h`
- Purpose: UDMA declarations and SG-array sync helpers.
- Important symbols: all UDMA entry points plus `ivtv_udma_sync_for_device/cpu`.
- Dependencies: `itv->udma` layout and DMA API.
- Integration role: shared contract used by YUV and framebuffer code.
- Risks: sync helpers assume `SG_handle` is valid and mapped.
- Study notes: useful for locating all host-to-decoder DMA call sites.

## `sources/bpf-next/drivers/media/pci/ivtv/ivtv-vbi.c`
- Purpose: VBI encode/decode, sliced/raw conversion, VBI reinsertion, and output-side WSS/VPS/closed-caption update handling.
- Important symbols: setters `ivtv_set_vps`, `ivtv_set_cc`, `ivtv_set_wss`; VBI writers `ivtv_write_vbi_from_user`, `ivtv_write_vbi`; converters `copy_vbi_data`, `ivtv_convert_ivtv_vbi`, `compress_raw_buf`, `compress_sliced_buf`; main processor `ivtv_process_vbi_data`; worker `ivtv_vbi_work_handler`.
- Dependencies: V4L2 sliced VBI structures, queue buffers, card output subdev (`SAA7127`), ioctl helper `ivtv_service2vbi`, and VBI state in `itv->vbi`.
- Integration role: transforms hardware/firmware VBI formats into V4L2-visible sliced/raw buffers and pushes outgoing VBI metadata to analog video output.
- Risks: multiple custom on-wire/container formats (`itv0`/`ITV0`, parity handling, SAV-based slicing) are encoded manually; buffer rewriting is endian/offset sensitive; payload queues for CC are bounded.
- Study notes: this file explains how VBI data moves between capture buffers, embedded MPEG private packets, decoder reinsertion, and analog output signaling.

## `sources/bpf-next/drivers/media/pci/ivtv/ivtv-vbi.h`
- Purpose: VBI subsystem declarations.
- Important symbols: user-write helper, buffer processor, work handler, CC disable helper.
- Dependencies: `struct ivtv`, `struct ivtv_buffer`.
- Integration role: interface shared by ioctl, IRQ, and stream code.
- Risks: header declares `ivtv_used_line` and `ivtv_set_vbi`, but those implementations are not visible in the provided subset.
- Study notes: this header confirms VBI processing is split across interrupt-time buffer parsing and deferred output updates.

## `sources/bpf-next/drivers/media/pci/ivtv/ivtv-version.h`
- Purpose: driver name and version constants.
- Important symbols: `IVTV_DRIVER_NAME`, `IVTV_VERSION`.
- Dependencies: used by querycap/status logging.
- Integration role: embeds driver identity into V4L2 capability and logging output.
- Risks: static version string can drift from build packaging if not updated consistently.
- Study notes: low complexity; mainly ABI-visible through `VIDIOC_QUERYCAP`.

## `sources/bpf-next/drivers/media/pci/ivtv/ivtv-yuv.c`
- Purpose: YUV playback support, including user-DMA frame upload, frame queueing, scaling/window calculations, filter programming, vsync-driven buffer rotation, and cleanup.
- Important symbols: `yuv_offset[]`; DMA prep `ivtv_yuv_prep_user_dma`; filter helpers `ivtv_yuv_filter_check`, `ivtv_yuv_filter`; geometry handlers `ivtv_yuv_handle_horizontal`, `ivtv_yuv_handle_vertical`, `ivtv_yuv_window_setup`; runtime helpers `ivtv_yuv_setup_frame`, `ivtv_yuv_setup_stream_frame`, `ivtv_yuv_udma_stream_frame`, `ivtv_yuv_prep_frame`, `ivtv_yuv_frame_complete`, `ivtv_yuv_close`.
- Dependencies: UDMA subsystem, decoder MMIO registers, vsync IRQ/workflow, OSD geometry from framebuffer code, and `yuv_playback_info` state.
- Integration role: implements the non-MPEG decode path and direct frame presentation logic for the PVR350-style YUV output engine.
- Risks: extensive hardware register programming with many empirically derived constants and comments describing “fudges”; frame setup depends on interlace heuristics, OSD tracking, and ring-buffer coordination with the IRQ handler.
- Study notes: this is the most hardware-tuned file in the subset. Read together with `ivtv_irq_vsync`, `IVTV_IOC_DMA_FRAME`, and `ivtvfb` OSD geometry handling.

## `sources/bpf-next/drivers/media/pci/ivtv/ivtv-yuv.h`
- Purpose: YUV constants and public function declarations.
- Important symbols: filter-table offsets, `IVTV_YUV_BUFFER_UV_OFFSET`, update bitmask flags, external `yuv_offset[]`.
- Dependencies: shared by IRQ, ioctl, and UDMA/YUV code.
- Integration role: documents the register-table offsets and the main YUV control entry points.
- Risks: constants are hardware/firmware-specific magic values.
- Study notes: handy reference for where UV data lives relative to Y planes and which update flags drive register programming.

## `sources/bpf-next/drivers/media/pci/ivtv/ivtvfb.c`
- Purpose: framebuffer driver exposing cx23415 OSD memory as `/dev/fb`, including mode setting, OSD geometry, palette/blanking, direct writes, and DMA-based OSD uploads.
- Important symbols: module params (`osd_*`, `force_pat`, `debug`); `struct osd_info`; firmware helpers `ivtvfb_get_framebuffer`, `ivtvfb_get_osd_coords`, `ivtvfb_set_osd_coords`; DMA path `ivtvfb_prep_dec_dma_to_device`, `ivtvfb_prep_frame`; fb ops `ivtvfb_write`, `ivtvfb_ioctl`, `ivtvfb_set_par`, `ivtvfb_pan_display`, `ivtvfb_blank`; init/cleanup `ivtvfb_init_card`, `ivtvfb_callback_init`, `ivtvfb_callback_cleanup`.
- Dependencies: ivtv firmware mailbox, UDMA, direct decoder registers, Linux fbdev core, PAT/write-combine handling, and YUV subsystem for OSD tracking.
- Integration role: adds overlay/framebuffer capabilities on top of the ivtv decoder and feeds OSD visibility/pan data back into YUV scaling logic.
- Risks: large amount of direct register programming and geometry validation; hardcodes OSD buffer size to a conservative constant after querying firmware; userspace DMA path requires strict alignment/pinning behavior; fbdev path depends on ivtv core already being initialized.
- Study notes: important bridge between traditional framebuffer APIs and the ivtv decoder/overlay engine; it also upgrades stream device caps to include `V4L2_CAP_VIDEO_OUTPUT_OVERLAY`.

## `sources/bpf-next/drivers/media/pci/mantis/Kconfig`
- Purpose: Kconfig entries for Mantis/Hopper PCI bridge support.
- Important symbols: `MANTIS_CORE`, `DVB_MANTIS`, `DVB_HOPPER`; frontend `select` lines gated by `MEDIA_SUBDRV_AUTOSELECT`.
- Dependencies: PCI, I2C, DVB core, input/RC infra.
- Integration role: build-time feature gating for the mantis PCI bridge family and its board-specific drivers.
- Risks: frontend selection is implicit when autosel is enabled; otherwise users must ensure dependencies are present.
- Study notes: Hopper support is layered on top of `MANTIS_CORE`, not standalone.

## `sources/bpf-next/drivers/media/pci/mantis/Makefile`
- Purpose: object composition for Mantis core, Mantis boards, and Hopper boards.
- Important symbols: `mantis_core-objs`, `mantis-objs`, `hopper-objs`, `obj-$(CONFIG_...)`, extra include path to `drivers/media/dvb-frontends/`.
- Dependencies: Kconfig symbols decide which composite modules are built.
- Integration role: maps source files to final kernel modules and ensures frontend headers are visible.
- Risks: object grouping implies shared symbols across split modules; include-path dependency is manual.
- Study notes: Hopper is a separate module from generic `mantis`, but both reuse `mantis_core`.

## `sources/bpf-next/drivers/media/pci/mantis/hopper_cards.c`
- Purpose: PCI driver for Hopper bridge boards, with probe/remove lifecycle and Hopper-specific IRQ handling.
- Important symbols: `hopper_irq_handler`, `hopper_pci_probe`, `hopper_pci_remove`, `hopper_pci_table`, `hopper_pci_driver`.
- Dependencies: mantis PCI/I2C/DMA/DVB/core helpers, CA handling via `mantis->mantis_ca`, Hopper board config from PCI ID `driver_data`.
- Integration role: board/module entry point that wires the generic mantis subsystems together for Hopper hardware.
- Risks: interrupt handler manually filters and clears multiple interrupt domains; probe unwind paths are staged and easy to regress; `schedule_work`/`queue_work` depend on side data like `mantis_ca` and `uart_work` already being initialized.
- Study notes: follow `driver_data` into `hopper_vp3028.c` to see how board config and frontend init get attached.

## `sources/bpf-next/drivers/media/pci/mantis/hopper_vp3028.c`
- Purpose: board-specific frontend initialization for the Hopper VP-3028 DVB-T card.
- Important symbols: `hopper_vp3028_config` (`zl10353_config`), `vp3028_frontend_init`, exported `vp3028_config` (`mantis_hwconfig`).
- Dependencies: mantis GPIO/power helpers, ZL10353 frontend attach API, board reset/power pins.
- Integration role: supplies the hardware description and frontend bring-up callback consumed by the Hopper PCI driver.
- Risks: power/reset sequencing is timing-based with fixed sleeps; frontend attach failure returns `-1` rather than a standard errno in one path.
- Study notes: the file is narrowly focused; the real device integration happens when `hopper_cards.c` passes `&vp3028_config` through PCI `driver_data`.

## `sources/bpf-next/drivers/media/pci/mantis/hopper_vp3028.h`
- Purpose: VP-3028 board ID and config declaration.
- Important symbols: `MANTIS_VP_3028_DVB_T`, `extern struct mantis_hwconfig vp3028_config`.
- Dependencies: `mantis_common.h`.
- Integration role: ties the PCI ID table to the board configuration object.
- Risks: none beyond requiring ID/config consistency.
- Study notes: small but essential for the Hopper board registration path.

## `sources/bpf-next/drivers/media/pci/mantis/mantis_ca.c`
- Purpose: EN50221 Conditional Access adapter implementation for Mantis boards, covering attribute memory, CAM I/O, slot reset/shutdown, slot polling, and registration.
- Important symbols: CA callbacks `mantis_ca_read_attr_mem`, `mantis_ca_write_attr_mem`, `mantis_ca_read_cam_ctl`, `mantis_ca_write_cam_ctl`, `mantis_ca_slot_reset`, `mantis_slot_status`; lifecycle `mantis_ca_init`, `mantis_ca_exit`.
- Dependencies: `mantis_hif_*` helpers for CAM access, DVB CA core, event manager init/exit, mantis PCI state and waitqueues.
- Integration role: exposes the Mantis CAM slot to DVB core and links IRQ-driven host-interface events to EN50221 operations.
- Risks: implementation only supports `slot == 0`; reset is timing-based; poll status trusts `ca->slot_state`; many operations are thin wrappers over lower-level HIF functions, so failures propagate directly.
- Study notes: this file is the CA-facing control layer; the actual CAM transport logic is elsewhere (`mantis_hif`, `mantis_link`, event manager).

## `sources/bpf-next/drivers/media/pci/mantis/mantis_ca.h`
- Purpose: CA lifecycle declarations.
- Important symbols: `mantis_ca_init`, `mantis_ca_exit`.
- Dependencies: `struct mantis_pci`.
- Integration role: enables core mantis setup/teardown code to optionally add CA support.
- Risks: none in the header.
- Study notes: minimal interface around the larger EN50221 implementation.
