## `sources/bpf-next/drivers/media/usb/usbtv/usbtv-audio.c`
- Purpose: ALSA capture side of the reverse-engineered `usbtv` driver. It exposes one fixed-format PCM capture stream and feeds it from a USB bulk endpoint.
- Important symbols/configuration: `snd_usbtv_digital_hw` hard-codes `S16_LE`, stereo, `48000 Hz`, bounded period sizes, and `USBTV_AUDIO_BUFFER`; `snd_stream` is the on/off state; `snd_trigger` defers start/stop work; `USBTV_AUDIO_ENDP`, `USBTV_AUDIO_URBSIZE`, `USBTV_AUDIO_HDRSIZE` drive USB transfer layout.
- Dependencies: ALSA PCM/card APIs, USB core URBs, and `usbtv_set_regs()` from core for device register programming.
- Integration role: `usbtv_audio_init()` creates a capture-only PCM device attached to the shared `struct usbtv`; `snd_usbtv_card_trigger()` schedules asynchronous hardware start/stop; suspend/resume hooks pause and resubmit the audio URB around video interface changes.
- Risks: audio enable/disable register tables are opaque reverse-engineered magic; `usbtv_audio_urb_received()` assumes `snd_substream`/runtime remain valid while streaming; `usb_submit_urb()` return values are mostly ignored on steady-state resubmits/start-resume; period notification coalesces multiple periods into one boolean `period_elapsed`.
- Study notes: the callback copies each `USBTV_CHUNK` payload into the ALSA ring with wrap handling, updates `snd_buffer_pos`/`snd_period_pos` under PCM stream lock, then resubmits the same URB.

## `sources/bpf-next/drivers/media/usb/usbtv/usbtv-core.c`
- Purpose: USB-driver entry point for `usbtv` and common vendor-register write helper.
- Important symbols/configuration: `usbtv_set_regs()` sends `USBTV_REQUEST_REG` vendor control writes; `usbtv_id_table` matches three supported device IDs; `module_usb_driver(usbtv_usb_driver)` registers probe/disconnect.
- Dependencies: USB core, `usbtv_video_init/free()`, `usbtv_audio_init/free()`, and V4L2 refcounting via `v4l2_device_get/put`.
- Integration role: `usbtv_probe()` validates the expected interface layout, computes `iso_size` from endpoint packet size/multiplier, allocates `struct usbtv`, then brings up video before audio; `usbtv_disconnect()` tears both down and hands final lifetime to the V4L2 device reference.
- Risks: probe assumes a very specific descriptor shape (`2` altsettings, `4` endpoints on altsetting `1`); partial-init error paths depend on V4L2 reference semantics and are easy to misread; only endpoint `0` of altsetting `1` is used for `iso_size`.
- Study notes: the “for simplicity we exploit the v4l2_device reference counting” comments explain why `usbtv` memory is not freed directly on disconnect/failure.

## `sources/bpf-next/drivers/media/usb/usbtv/usbtv-video.c`
- Purpose: V4L2 capture pipeline for USBTV007, including norm/input selection, frame assembly from isochronous chunks, controls, and vb2 queue handling.
- Important symbols/configuration: `norm_params[]` maps TV standards to `720x480` or `720x576`; `usbtv_select_norm()` and `usbtv_select_input()` push large reverse-engineered register tables; `usbtv_chunk_to_vbuf()` reconstructs interlaced YUYV frames from `USBTV_CHUNK` pieces; `usbtv_vb2_ops`, `usbtv_ioctl_ops`, and `usbtv_ctrl_ops` define the userspace API.
- Dependencies: V4L2 core/ioctls/controls, videobuf2-vmalloc, USB isochronous URBs, shared `usbtv_set_regs()`, and audio suspend/resume helpers during capture start.
- Integration role: `usbtv_video_init()` initializes queue, controls, V4L2 device, and video node; `usbtv_start()` switches USB altsettings, programs capture registers, then submits `USBTV_ISOC_TRANSFERS` URBs; `usbtv_image_chunk()` fills queued vb2 buffers and completes them on frame boundaries.
- Risks: frame completion depends on chunk headers and `odd`/`last_odd` transitions, so malformed streams can silently drop or mark buffers error; many hardware register writes are undocumented; `usbtv_s_ctrl()` performs read-modify-write over vendor control messages and is sensitive to device response correctness.
- Study notes: the core data-path logic is `usbtv_iso_cb()` -> `usbtv_image_chunk()` -> `usbtv_chunk_to_vbuf()`. The comments around chunk geometry are essential for understanding the unusual 1.5-chunk-per-line packing.

## `sources/bpf-next/drivers/media/usb/usbtv/usbtv.h`
- Purpose: shared definitions for the `usbtv` driver: hardware constants, chunk parsing macros, per-device state, and cross-file prototypes.
- Important symbols/configuration: endpoint IDs (`0x81` video, `0x83` audio), register base/request IDs, isoch/bulk sizing constants, chunk-header macros (`USBTV_MAGIC_OK`, `USBTV_FRAME_ID`, `USBTV_ODD`, `USBTV_CHUNK_NO`), `USBTV_TV_STD`, and `struct usbtv`.
- Dependencies: USB, V4L2, videobuf2, ALSA types.
- Integration role: central ABI between `usbtv-core.c`, `usbtv-video.c`, and `usbtv-audio.c`; `struct usbtv` holds both V4L2 and ALSA state plus USB-transfer bookkeeping.
- Risks: the `USBTV_ODD` macro shifts by `15` after masking `0x0000f000`, which is unusual and worth double-checking when reasoning about field detection; many constants are magic numbers derived from reverse engineering.
- Study notes: `struct usbtv` layout makes lifetime coupling explicit: one USB device object owns both video and audio subsystems.

## `sources/bpf-next/drivers/media/usb/uvc/Kconfig`
- Purpose: build-time configuration for the UVC driver.
- Important symbols/configuration: `CONFIG_USB_VIDEO_CLASS` is a tristate depending on `VIDEO_DEV`, selects `VIDEOBUF2_VMALLOC` and `UVC_COMMON`; `CONFIG_USB_VIDEO_CLASS_INPUT_EVDEV` optionally registers an input device for camera button events and defaults to `y`.
- Dependencies: Kconfig symbols `VIDEO_DEV`, `INPUT`, `UVC_COMMON`, `VIDEOBUF2_VMALLOC`.
- Integration role: controls whether `uvcvideo` is built and whether input-event support is compiled in.
- Risks: none in code flow, but build features depend on Kconfig relationships; the input-event option is gated by both `USB_VIDEO_CLASS` and input subsystem availability.
- Study notes: this file is the top-level feature gate for the entire `drivers/media/usb/uvc` subtree.

## `sources/bpf-next/drivers/media/usb/uvc/Makefile`
- Purpose: object composition for the `uvcvideo` kernel module.
- Important symbols/configuration: `uvcvideo-objs` lists core translation units; `uvc_entity.o` is conditional on `CONFIG_MEDIA_CONTROLLER`; `obj-$(CONFIG_USB_VIDEO_CLASS) += uvcvideo.o`.
- Dependencies: Kbuild and `CONFIG_MEDIA_CONTROLLER`.
- Integration role: shows that metadata, debugfs, control, queue, status, and iSight support are all linked into the same module.
- Risks: none at runtime, but media-controller support changes the object graph.
- Study notes: this is the fastest file to identify the main source split of the UVC driver.

## `sources/bpf-next/drivers/media/usb/uvc/uvc_ctrl.c`
- Purpose: full UVC control layer: static control descriptors/mappings, V4L2 control enumeration, get/set/transaction handling, dynamic XU support, event delivery, and resume-time restore.
- Important symbols/configuration: `uvc_ctrls[]` describes stock UVC controls; `uvc_ctrl_mappings[]` maps them to V4L2 IDs/types; helpers like `uvc_get_le_value()` / `uvc_set_le_value()` implement generic bitfield extraction/injection; `uvc_ctrl_begin()` and `__uvc_ctrl_commit()` provide transactional set/rollback; `MAX_QUERY_RETRIES` limits descriptor/cache retries.
- Dependencies: USB control transfers via `uvc_query_ctrl()`, V4L2 extended controls/events, UVC entity/chain structures, PM helpers, workqueues for async status events.
- Integration role: this is the policy bridge between raw UVC entities/selectors and userspace-facing V4L2 controls. It initializes control state per chain, validates access rules, emits events, and restores modified controls after reset-resume.
- Risks: large amount of device-quirk handling implies many non-compliant devices; compound controls require manual `copy_{to,from}_user()` and careful size handling; asynchronous controls hold PM references and per-handle ownership, so cleanup ordering matters; cache coherence between hardware and `uvc_data` is subtle.
- Study notes: useful reading order is `uvc_ctrls[]`/`uvc_ctrl_mappings[]`, then `uvc_find_control()`, then transaction path `uvc_ctrl_set()` -> `__uvc_ctrl_commit()`, then dynamic-XU path `uvc_xu_ctrl_query()` / `uvc_ctrl_add_mapping()`.

## `sources/bpf-next/drivers/media/usb/uvc/uvc_debugfs.c`
- Purpose: debugfs exposure for per-stream UVC statistics.
- Important symbols/configuration: `uvc_debugfs_root_dir`, `UVC_DEBUGFS_BUF_SIZE`, `uvc_debugfs_stats_fops`; stream directories are named `bus-dev-intf`.
- Dependencies: debugfs, USB identifiers, and `uvc_video_stats_dump()`.
- Integration role: `uvc_debugfs_init()` creates a global `uvcvideo` directory under `usb_debug_root`; `uvc_debugfs_init_stream()` adds a read-only `stats` file for each registered stream.
- Risks: output is snapshot-at-open only; fixed-size `1024`-byte buffer may truncate statistics depending on `uvc_video_stats_dump()`.
- Study notes: low-risk observability hook, separate from the data path.

## `sources/bpf-next/drivers/media/usb/uvc/uvc_driver.c`
- Purpose: main UVC USB driver: descriptor parsing, entity/stream discovery, device/chain registration, probe/disconnect/suspend/resume, privacy GPIO support, module parameters, and huge USB ID quirk table.
- Important symbols/configuration: `uvc_probe()`, `uvc_parse_control()`, `uvc_parse_streaming()`, `uvc_scan_device()`, `uvc_register_chains()`, and `uvc_ids[]`; module params include `clock`, `hwtimestamps`, `nodrop`, `quirks`, `trace`, `timeout`; privacy GPIO is modeled as an extra entity.
- Dependencies: USB core, V4L2/media-controller APIs, control/status/video/queue/meta submodules, GPIO consumer API, descriptor helpers, PM/autosuspend.
- Integration role: orchestrates the whole driver lifecycle. Probe parses VC/VS descriptors into entities and streams, constructs video chains, initializes controls, registers video/meta nodes, sets up status/IRQ handling, and applies device quirks.
- Risks: descriptor parsing is complex and defensive because many devices are malformed; chain scanning has both strict and fallback heuristics, so topology bugs can be hard to reason about; probe error unwinding crosses multiple subsystem registrations; the static USB ID table embeds many per-device behavior overrides.
- Study notes: best study path is descriptor parsing (`uvc_parse_*`) -> chain construction (`uvc_scan_*`) -> node registration (`uvc_register_*`) -> lifecycle (`uvc_probe`, suspend/resume). The file doubles as the quirk knowledge base for broken hardware.

## `sources/bpf-next/drivers/media/usb/uvc/uvc_entity.c`
- Purpose: media-controller entity/pad/link registration for UVC chains.
- Important symbols/configuration: `uvc_mc_init_entity()`, `uvc_mc_create_links()`, `uvc_mc_register_entities()`, and empty `uvc_subdev_ops`.
- Dependencies: media controller APIs, V4L2 subdev registration, entity lookup by ID from `uvc_driver.c`.
- Integration role: after a `uvc_video_chain` is built, this file turns non-streaming units into subdev entities and creates immutable enabled links between source/sink pads, or attaches pads to the stream video node entity.
- Risks: link creation trusts `baSourceID`/pad layout built earlier; failures partly depend on whether streaming terminals already got video devices; most unit types are mapped to generic media functions due to limited granularity.
- Study notes: only compiled when `CONFIG_MEDIA_CONTROLLER=y`; useful mainly for graph topology, not streaming logic.

## `sources/bpf-next/drivers/media/usb/uvc/uvc_isight.c`
- Purpose: alternate payload decoder for Apple built-in iSight cameras, which are near-UVC but use one header packet per frame instead of per-payload headers.
- Important symbols/configuration: `isight_decode()` detects the proprietary header signature and advances frame state; `uvc_video_decode_isight()` iterates isochronous packets and handles frame transitions via `-EAGAIN`.
- Dependencies: UVC queue/buffer types and general streaming infrastructure from `uvcvideo.h`.
- Integration role: plugs into the generic UVC streaming engine for devices carrying the `UVC_QUIRK_BUILTIN_ISIGHT` quirk.
- Risks: synchronization relies on matching fixed magic bytes and may drop packets until a header is seen; only handles data copy/frame-boundary detection, not metadata.
- Study notes: the header format comment is the key artifact here; the decoder is intentionally minimal and specialized.

## `sources/bpf-next/drivers/media/usb/uvc/uvc_metadata.c`
- Purpose: V4L2 metadata-node support for UVC streams, including format negotiation and optional Microsoft XU metadata enablement.
- Important symbols/configuration: `uvc_meta_ioctl_ops` / `uvc_meta_fops`; default format is `V4L2_META_FMT_UVC`; `uvc_meta_detect_msxu()` probes the Microsoft XU metadata control and may set `UVC_QUIRK_MSXU_META`.
- Dependencies: V4L2 meta capture ioctls, vb2, USB/UVC control queries, entity list scanning for the MS XU GUID.
- Integration role: registers a sibling metadata capture node per stream, sharing the underlying video streaming activity; `uvc_meta_init()` computes the device’s supported metadata formats list.
- Risks: metadata streaming is dependent on video streaming but enforced indirectly by queue ops; XU probing mutates device state by sending `SET_CUR`; userspace buffer sizes are clamped only to a minimum here, not validated against any per-device metadata maximum in this file.
- Study notes: this file is largely control-plane code; actual metadata payload production/packing lives elsewhere.

## `sources/bpf-next/drivers/media/usb/uvc/uvc_queue.c`
- Purpose: videobuf2-backed queue management for UVC video and metadata buffers, including disconnect cancellation and async buffer completion.
- Important symbols/configuration: `uvc_queue_qops` vs `uvc_meta_queue_qops`; `uvc_queue_cancel()` marks queues disconnected; `uvc_queue_next_buffer()` and `uvc_queue_buffer_release()` manage refcounted buffer lifetime; `uvc_no_drop_param` controls whether errored buffers are requeued or returned as errors.
- Dependencies: vb2/vmalloc, UVC streaming start/stop hooks, PM helpers, timestamp update helper `uvc_video_clock_update()`.
- Integration role: this is the common queue substrate used by registered video and metadata nodes. It serializes vb2 operations with a mutex and uses an IRQ-side list for buffers consumed by URB handlers.
- Risks: mixed mutex/spinlock/refcount lifetime is subtle; disconnect handling depends on `UVC_QUEUE_DISCONNECTED` being set under `irqlock`; output buffers and capture buffers have different `bytesused` semantics; requeue-on-error behavior is module-parameter dependent.
- Study notes: data-path readers should focus on `uvc_buffer_prepare()`, `uvc_buffer_queue()`, `uvc_queue_next_buffer()`, and `uvc_queue_cancel()`. This file does not decode payloads; it only manages buffer ownership and completion.
