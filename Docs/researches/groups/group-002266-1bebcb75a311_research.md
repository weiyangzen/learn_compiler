## `sources/bpf-next/drivers/media/usb/pvrusb2/pvrusb2-hdw-internal.h`
- Purpose: private driver-internal hardware state and control metadata for the `pvrusb2` USB capture path; explicitly not for public-facing V4L/sysfs layers.
- Important symbols/configuration: `struct pvr2_hdw` is the core state container; `struct pvr2_ctl_info` defines control behavior via function pointers; `struct pvr2_ctrl` binds a control definition to one hardware instance. Key constants include USB endpoints (`PVR2_VID_ENDPOINT`, `PVR2_VBI_ENDPOINT`), firmware/pathway states, `FREQTABLE_SIZE`, and lock helpers `LOCK_TAKE` / `LOCK_GIVE`.
- Dependencies: Linux USB, V4L2, I2C, workqueue, timers, cx2341x MPEG control APIs, IR I2C init data, and local device-attribute/stream headers.
- Integration role: shared backbone for `pvrusb2-hdw.c`, I2C glue, encoder management, and any module that mutates core hardware state or control state.
- Risks: `struct pvr2_hdw` is large and highly stateful, with many booleans that participate in the state machine; incorrect transitions or stale dirty flags can break streaming. Lock discipline relies on macros plus debug booleans rather than type-safe wrappers.
- Study notes: focus first on `pvr2_hdw` state bits, control dirty tracking, timers, and the split between public API in `pvrusb2-hdw.h` and private internals here.

## `sources/bpf-next/drivers/media/usb/pvrusb2/pvrusb2-hdw.c`
- Purpose: main hardware implementation for device bring-up, firmware upload, control definition/commit, USB command transport, subdevice coordination, and the streaming state machine.
- Important symbols/configuration: module params (`ctlchg`, `procreload`, `tuner[]`, `video_std[]`, `tolerance[]`, `tv_freq`, `radio_freq`); static control table `control_defs[]`; dynamic MPEG controls from `mpeg_ids[]`; firmware loaders `pvr2_upload_firmware1/2`; state evaluators `state_eval_*`; USB control transport `pvr2_send_request_ex`; pipeline commit path `pvr2_hdw_commit_setup/execute`.
- Dependencies: local encoder/I2C/eeprom/std/debug/audio headers; V4L2 subdev APIs; cx2341x control helpers; USB bulk/control messaging; firmware loader.
- Integration role: central orchestrator used by probe/context code, sysfs/V4L wrappers, I2C core, stream layer, and subdevice-specific update hooks.
- Risks: very dense implicit state machine with timer-driven transitions and side effects. Errors in pathway/encoder/decoder ordering can stall or wedge capture. USB control path marks device unusable on many failures, so transient errors can cascade. `freqSelector` semantics are subtle and worth double-checking because radio/TV branches are easy to misread.
- Study notes: read in this order: `pvr2_hdw_create` -> `pvr2_hdw_setup_low` -> `pvr2_hdw_commit_execute` -> `pvr2_hdw_state_update/eval`. The control table and `VCREATE_FUNCS` macros explain most basic control storage.

## `sources/bpf-next/drivers/media/usb/pvrusb2/pvrusb2-hdw.h`
- Purpose: public hardware-facing interface for the rest of the driver stack.
- Important symbols/configuration: internal control IDs `PVR2_CID_*`, input values `PVR2_CVAL_INPUT_*`, stream config enum `enum pvr2_config`, driver master states `PVR2_STATE_*`, and exported APIs for lifecycle, controls, streaming, GPIO, firmware/debug access, and state reports.
- Dependencies: USB, V4L2 device headers, stream/control abstractions from local headers.
- Integration role: contract consumed by context, sysfs, V4L2, debug, and likely DVB layers without exposing the full private `struct pvr2_hdw`.
- Risks: header mixes stable API with debugging and low-level transport helpers, so callers can bypass higher-level sequencing if misused.
- Study notes: map each exported function here back to its implementation in `pvrusb2-hdw.c`; the comments on `PVR2_STATE_*` summarize the intended lifecycle well.

## `sources/bpf-next/drivers/media/usb/pvrusb2/pvrusb2-i2c-core.c`
- Purpose: implements the device’s custom I2C adapter on top of FX2 USB commands, including IR emulation and hardware-specific address hacks.
- Important symbols/configuration: module params `i2c_scan`, `ir_mode[]`, `disable_autoload_ir_video`; low-level ops `pvr2_i2c_write/read/basic_op`; special handlers `i2c_24xxx_ir`, `i2c_hack_wm8775`, `i2c_hack_cx25840`, `i2c_black_hole`; adapter entrypoints `pvr2_i2c_xfer`, `pvr2_i2c_functionality`; setup/teardown `pvr2_i2c_core_init/done`.
- Dependencies: Linux I2C core, IR keyboard I2C helpers, FX2 command protocol, `pvr2_hdw` internal command buffer and lock.
- Integration role: bridges V4L2 subdevice probing/control to this USB hardware; also auto-binds IR receiver/transceiver I2C clients.
- Risks: adapter only supports a narrow subset of I2C transaction shapes; unsupported probe patterns fail intentionally. The cx25840 hack can permanently disable access and render hardware unusable if a wedge signature is detected.
- Study notes: the `hdw->i2c_func[address]` dispatch table is the key abstraction; hardware quirks are encoded as per-address function overrides rather than generic I2C behavior.

## `sources/bpf-next/drivers/media/usb/pvrusb2/pvrusb2-i2c-core.h`
- Purpose: minimal declaration header for I2C core setup/teardown.
- Important symbols/configuration: `pvr2_i2c_core_init`, `pvr2_i2c_core_done`.
- Dependencies: forward declaration of `struct pvr2_hdw`.
- Integration role: lets hardware lifecycle code initialize and remove the custom I2C adapter without exposing implementation details.
- Risks: none in the header itself; it is intentionally thin.
- Study notes: all meaningful behavior lives in `pvrusb2-i2c-core.c`.

## `sources/bpf-next/drivers/media/usb/pvrusb2/pvrusb2-io.c`
- Purpose: reusable USB streaming buffer pool and URB lifecycle manager.
- Important symbols/configuration: `struct pvr2_stream`, `struct pvr2_buffer`, buffer lists (`idle`, `queued`, `ready`), resize logic `pvr2_stream_buffer_count`, completion handler `buffer_complete`, queueing API `pvr2_buffer_queue`, tolerance counters `fail_count/fail_tolerance`.
- Dependencies: USB URBs, kernel lists, spinlocks plus mutexes, debug tracing.
- Integration role: supplies the lower-level streaming transport consumed by hardware setup and higher-level readers.
- Risks: mixed mutex and spinlock ownership around shared counters/lists requires discipline. `pvr2_buffer_queue` ignores `usb_submit_urb`’s return value, so submission failure may not propagate immediately.
- Study notes: understand the three-list state model first; most functions just move buffers among those states and keep byte/count accounting coherent.

## `sources/bpf-next/drivers/media/usb/pvrusb2/pvrusb2-io.h`
- Purpose: public interface for the stream/buffer transport layer.
- Important symbols/configuration: `enum pvr2_buffer_state`, `struct pvr2_stream_stats`, lifecycle APIs for stream creation/setup, buffer count control, buffer accessors, queueing, and stats.
- Dependencies: USB and list headers; opaque `pvr2_stream`/`pvr2_buffer` types.
- Integration role: used by hardware code and read-path code without exposing internal list/URB details.
- Risks: callers must respect buffer state expectations; the API is intentionally low-level and does not enforce sequencing itself.
- Study notes: pair this header with `pvrusb2-io.c` to see the ownership rules for buffers.

## `sources/bpf-next/drivers/media/usb/pvrusb2/pvrusb2-ioread.c`
- Purpose: user-read helper that sits atop `pvr2_stream`, manages a fixed buffer set, optional sync-key search, and safe copying to userspace.
- Important symbols/configuration: `BUFFER_COUNT` = 32, `BUFFER_SIZE` = page-aligned `0x4000`; `struct pvr2_ioread`; setup/start/stop helpers; sync-key state machine (`sync_state`, `sync_buf_offs`, `sync_trashed_count`); read path `pvr2_ioread_read`.
- Dependencies: stream/buffer layer, userspace copy API, mutexes, memory allocation.
- Integration role: converts asynchronous stream buffers into a pull-based read interface suitable for file operations elsewhere in the driver.
- Risks: buffering policy delays output until half the pool is filled; this trades latency for smoother delivery. Sync-key filtering can discard leading data intentionally. Errors during requeue stop the reader and lose in-flight data.
- Study notes: distinguish transport state (`enabled`) from flow gating (`spigot_open`, `stream_running`) and from sync replay state (`sync_state == 2` repeats the sync key back into the client stream).

## `sources/bpf-next/drivers/media/usb/pvrusb2/pvrusb2-ioread.h`
- Purpose: exported interface for the read helper.
- Important symbols/configuration: create/destroy/setup APIs, sync key configuration, enable toggle, availability probe, and read operation.
- Dependencies: stream interface from `pvrusb2-io.h`.
- Integration role: gives upper layers a stable pull-oriented API over the lower streaming engine.
- Risks: availability/read semantics are nonblocking-style (`-EAGAIN`) and callers need to handle that correctly.
- Study notes: behavior is simple at the API surface; the interesting logic is the internal buffering and sync filter in `pvrusb2-ioread.c`.

## `sources/bpf-next/drivers/media/usb/pvrusb2/pvrusb2-main.c`
- Purpose: module entrypoint and USB driver registration.
- Important symbols/configuration: global debug mask `pvrusb2_debug`, USB driver struct `pvr_driver`, probe/disconnect hooks, module metadata, and init/exit functions.
- Dependencies: USB core, context layer, device table from `pvrusb2-devattr.h`, V4L2/sysfs integration.
- Integration role: top-level glue that turns USB enumeration into a `pvr2_context` and then attaches V4L2/DVB/sysfs frontends.
- Risks: thin file, but probe failure handling depends entirely on `pvr2_context_create`; any resource ordering bugs live downstream.
- Study notes: this file is mostly registration glue; use it to identify the real lifecycle root (`pvr2_context_create` and `pvr_setup_attach`).

## `sources/bpf-next/drivers/media/usb/pvrusb2/pvrusb2-std.c`
- Purpose: parses and formats V4L2 video standard bitmasks into driver-specific readable tokens.
- Important symbols/configuration: grouped standard masks (`CSTD_PAL`, `CSTD_NTSC`, etc.), mapping tables `std_groups[]` and `std_items[]`, parser `pvr2_std_str_to_id`, formatter `pvr2_std_id_to_str`, usable-mask helper `pvr2_std_get_usable`.
- Dependencies: V4L2 standard bit definitions, kernel string/memory helpers.
- Integration role: used by control conversion paths for standard-mask controls in the hardware layer and sysfs.
- Risks: parser is strict about formatting and token names; unsupported combinations return failure rather than partial parsing.
- Study notes: the string form is `GROUP-item/item;GROUP-item`, and formatting is designed to round-trip with the parser.

## `sources/bpf-next/drivers/media/usb/pvrusb2/pvrusb2-std.h`
- Purpose: declarations for video-standard parse/format helpers.
- Important symbols/configuration: prototypes for `pvr2_std_str_to_id`, `pvr2_std_id_to_str`, `pvr2_std_get_usable`.
- Dependencies: V4L2 standard types.
- Integration role: shared utility surface for control and sysfs code needing symbolic standard names.
- Risks: none in the header itself.
- Study notes: comments here accurately describe the accepted grammar and return conventions.

## `sources/bpf-next/drivers/media/usb/pvrusb2/pvrusb2-sysfs.c`
- Purpose: builds sysfs representation for device identity and every control, with optional debug interface.
- Important symbols/configuration: `struct pvr2_sysfs`, per-control `struct pvr2_sysfs_ctl_item`, attribute show/store handlers, `class_dev_create/destroy`, `pvr2_sysfs_add_controls`, global class `pvr2_class`.
- Dependencies: control API (`pvr2_ctrl_*`), hardware API, context/channel infrastructure, sysfs/device core, optional debug interface under `CONFIG_VIDEO_PVRUSB2_DEBUGIFC`.
- Integration role: exposes runtime control metadata and values to userspace outside V4L2 proper, and ties sysfs lifecycle to the driver context/channel model.
- Risks: dynamically creates many attributes/groups; partial creation failures leave a best-effort interface rather than aborting wholesale. Writes commit controls immediately via `pvr2_hdw_commit_ctl`, so sysfs writes participate directly in the hardware state machine.
- Study notes: `store_val_any` is the central write path. The per-control group naming scheme is `ctl_<control-name>`.

## `sources/bpf-next/drivers/media/usb/pvrusb2/pvrusb2-sysfs.h`
- Purpose: sysfs integration declarations with build-time stubs when sysfs support is disabled.
- Important symbols/configuration: `pvr2_sysfs_class_create`, `pvr2_sysfs_class_destroy`, `pvr2_sysfs_create`, plus `#ifdef CONFIG_VIDEO_PVRUSB2_SYSFS` no-op fallbacks.
- Dependencies: context header for `struct pvr2_context`.
- Integration role: lets main/context code call sysfs hooks unconditionally regardless of Kconfig.
- Risks: none beyond the usual conditional-compilation split.
- Study notes: useful example of keeping higher-level code free of `#ifdef` noise.

## `sources/bpf-next/drivers/media/usb/pvrusb2/pvrusb2-util.h`
- Purpose: byte-pack/unpack macros for 32-bit little-endian and big-endian values in command buffers.
- Important symbols/configuration: `PVR2_DECOMPOSE_LE/BE` and `PVR2_COMPOSE_LE/BE`.
- Dependencies: assumes `u32` is visible from includers.
- Integration role: used by register read/write and likely other command-buffer code to marshal FX2/encoder protocol values.
- Risks: macros evaluate arguments multiple times and are not type-safe; callers should avoid side-effecting expressions.
- Study notes: this is purely ABI/binary-tooling glue for device command serialization.
