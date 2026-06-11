## `sources/bpf-next/drivers/media/v4l2-core/v4l2-device.c`
- Purpose: lifecycle glue for `struct v4l2_device` and attached `struct v4l2_subdev`, including registration, naming, reference counting, disconnection, and subdev node creation.
- Important symbols: `v4l2_device_register()`, `v4l2_device_unregister()`, `__v4l2_device_register_subdev()`, `__v4l2_device_register_subdev_nodes()`, `v4l2_device_unregister_subdev()`, `v4l2_device_put()`, `v4l2_device_set_name()`.
- Dependencies: core device model (`get_device()`, `dev_set_drvdata()`), V4L2 ctrl aggregation (`v4l2_ctrl_add_handler()`), media controller entity registration under `CONFIG_MEDIA_CONTROLLER`, and bus-specific teardown via `v4l2_i2c_subdev_unregister()` / `v4l2_spi_subdev_unregister()`.
- Integration role: this is the hub that binds bridge drivers to subdevs, keeps module refs alive, publishes per-subdev `/dev/v4l-subdev*` nodes, and tears the graph down in the right order.
- Risks: registration error paths are subtle because module refs, media entities, internal callbacks, and device nodes are all conditionally acquired; the cleanup loop in `__v4l2_device_register_subdev_nodes()` assumes successful registrations are contiguous from list start.
- Study notes: watch `sd->owner_v4l2_dev` semantics closely; it avoids double module pinning when a bridge and subdev share the same module owner.

## `sources/bpf-next/drivers/media/v4l2-core/v4l2-dv-timings.c`
- Purpose: shared helpers for digital video timings, including preset enumeration, validation/matching, CVT/GTF detection, aspect/time-per-frame math, HDMI colorimetry decoding, EDID helpers, CEC physical-address helpers, and debugfs infoframe export.
- Important symbols: `v4l2_dv_timings_presets[]`, `v4l2_valid_dv_timings()`, `v4l2_enum_dv_timings_cap()`, `v4l2_match_dv_timings()`, `v4l2_detect_cvt()`, `v4l2_detect_gtf()`, `v4l2_hdmi_rx_colorimetry()`, `v4l2_num_edid_blocks()`, `v4l2_get_edid_phys_addr()`, `v4l2_set_edid_phys_addr()`, `v4l2_debugfs_if_alloc()`.
- Dependencies: V4L2 timings structs/macros, HDMI infoframe types from `linux/hdmi.h`, CEC EDID utilities, rational approximation helpers, `math64`, and `debugfs` under `CONFIG_DEBUG_FS`.
- Integration role: provides policy-free timing and metadata helpers that capture/receiver/bridge drivers can call instead of reimplementing protocol math and EDID parsing.
- Risks: several paths encode standard-specific assumptions directly in arithmetic and flag interpretation; ABI-sensitive callers must ensure header constants match these expectations. The YCbCr extended-colorimetry mappings for `XV_YCC_601`/`XV_YCC_709` look worth double-checking against spec intent.
- Study notes: reduced-blanking handling is split across validation, matching, and CVT/GTF detection; when tracing a mode issue, follow `flags`, `standards`, and pixelclock rounding together.

## `sources/bpf-next/drivers/media/v4l2-core/v4l2-event.c`
- Purpose: per-filehandle V4L2 event subscription, queuing, dequeue, overflow handling, and source-change event coalescing.
- Important symbols: `v4l2_event_dequeue()`, `v4l2_event_queue()`, `v4l2_event_queue_fh()`, `v4l2_event_subscribe()`, `v4l2_event_unsubscribe()`, `v4l2_event_unsubscribe_all()`, `v4l2_src_change_event_subscribe()`, internal ring helpers `sev_pos()` and `__v4l2_event_queue_fh()`.
- Dependencies: `struct v4l2_fh`, `struct video_device`, waitqueues, `fh_lock`, and optional per-event ops (`add`, `del`, `replace`, `merge`).
- Integration role: this is the shared event transport used by ioctl `VIDIOC_DQEVENT` and driver event producers; it lets one device fan out events to many open filehandles.
- Risks: queue-overflow behavior depends on `elems` and custom `replace`/`merge` callbacks; a bad callback can silently lose payload semantics. Timestamp conversion is deferred until dequeue, not stored as `timespec64`.
- Study notes: subscription state lives under both `subscribe_lock` and `fh_lock`; the lock ordering here matters if debugging deadlocks or missed wakeups.

## `sources/bpf-next/drivers/media/v4l2-core/v4l2-fh.c`
- Purpose: common setup/teardown for `struct v4l2_fh`, the per-open-file V4L2 handle carrying priority, controls, and event state.
- Important symbols: `v4l2_fh_init()`, `v4l2_fh_add()`, `v4l2_fh_open()`, `v4l2_fh_del()`, `v4l2_fh_exit()`, `v4l2_fh_release()`, `v4l2_fh_is_singular()`.
- Dependencies: V4L2 priority handling, event core, media-source disable path, and `video_device` bookkeeping (`fh_list`, `fh_lock`, `valid_ioctls`).
- Integration role: drivers using the standard V4L2 filehandle model call these helpers from open/release paths to get priority ioctls, event queues, and control-handler inheritance “for free”.
- Risks: `v4l2_fh_is_singular()` calls `list_is_singular(&fh->list)`, which is unusual because `list_is_singular()` normally expects the list head, not a member node; this is worth verifying if singular-open behavior matters.
- Study notes: `v4l2_fh_init()` sets `VIDIOC_G_PRIORITY`/`VIDIOC_S_PRIORITY` bits directly because generic valid-ioctl derivation cannot infer fh usage.

## `sources/bpf-next/drivers/media/v4l2-core/v4l2-flash-led-class.c`
- Purpose: adapter layer that exposes LED flash-class devices as V4L2 flash subdevs with standard V4L2 controls and async registration.
- Important symbols: conversion helpers `__intensity_to_led_brightness()` / `__led_brightness_to_intensity()`, control ops `v4l2_flash_g_volatile_ctrl()` / `v4l2_flash_s_ctrl()`, `v4l2_flash_init_controls()`, `__sync_device_with_v4l2_controls()`, `v4l2_flash_init()`, `v4l2_flash_indicator_init()`, `v4l2_flash_release()`.
- Dependencies: LED flash class API, V4L2 control framework, media entities, async subdev registration, firmware-node handles, and subdev internal open/close hooks.
- Integration role: camera/flash drivers can register a flash or indicator LED once and get a standard V4L2 control surface plus a `MEDIA_ENT_F_FLASH` entity.
- Risks: mode-dependent behavior is easy to misread: torch brightness writes are ignored unless torch mode is active, and software strobe commands return `-EBUSY` outside flash/software-strobe mode. Open/close also temporarily disable sysfs/LED triggers for exclusive V4L2 control.
- Study notes: `ctrls[]` only stores controls up to `STROBE_SOURCE`; read-only status/fault controls are created but not indexed there, so follow the handler rather than the array if extending behavior.

## `sources/bpf-next/drivers/media/v4l2-core/v4l2-fwnode.c`
- Purpose: parser and bridge layer for firmware-described media endpoints, connectors, and async subdevice references across DT/ACPI/software-node setups.
- Important symbols: bus conversion table `buses[]`, endpoint parsers for CSI-2/parallel/CSI-1, `v4l2_fwnode_endpoint_parse()`, `v4l2_fwnode_endpoint_alloc_parse()`, `v4l2_fwnode_parse_link()`, connector parsing helpers, `v4l2_fwnode_device_parse()`, `v4l2_async_register_subdev_sensor()`.
- Dependencies: generic firmware-node property API, graph API, ACPI/OF, V4L2 async notifier core, subdev privacy LED helpers, and internal subdev private header.
- Integration role: this file converts firmware graph descriptions into V4L2 media-bus configs and async connection objects, especially for camera sensors and external connectors.
- Risks: endpoint parsing has many fallback paths and “guess” modes; duplicate lane definitions can silently force default lane mapping, and `NULL` endpoint input returns `-EPROBE_DEFER` rather than a hard parse error.
- Study notes: the ACPI integer-argument reference walker is a key special case here; it resolves endpoints indirectly by descending child nodes with matching integer properties, which is materially different from DT phandle behavior.

## `sources/bpf-next/drivers/media/v4l2-core/v4l2-h264.c`
- Purpose: stateless H.264 decoder helper for constructing P/B0/B1 reference lists from V4L2 decode controls and DPB entries.
- Important symbols: `v4l2_h264_init_reflist_builder()`, comparators `v4l2_h264_p_ref_list_cmp()` / `v4l2_h264_b0_ref_list_cmp()` / `v4l2_h264_b1_ref_list_cmp()`, `reorder_field_reflist()`, `v4l2_h264_build_p_ref_list()`, `v4l2_h264_build_b_ref_lists()`.
- Dependencies: stateless H.264 control structs from `media/v4l2-h264.h`, `sort_r()`, DPB flags/field markers, and debug logging.
- Integration role: hardware decoder drivers can hand this file current decode params plus DPB state and receive hardware-ready reference list ordering without reimplementing H.264 spec sorting rules.
- Risks: the equality check in `v4l2_h264_build_b_ref_lists()` uses `memcmp(b1_reflist, b0_reflist, builder->num_valid)`, which compares only `num_valid` bytes rather than `num_valid * sizeof(*reflist)`; that looks like a real correctness bug in the visible code.
- Study notes: field pictures are handled by expanding a frame entry into separate top/bottom references first, then reordering by parity after sorting; follow `cur_pic_fields` and `v4l2_h264_get_poc()` together.

## `sources/bpf-next/drivers/media/v4l2-core/v4l2-i2c.c`
- Purpose: helper layer for I2C-backed V4L2 subdevices: naming, init, dynamic instantiation, address helpers, and tuner probe-address tables.
- Important symbols: `v4l2_i2c_subdev_init()`, `v4l2_i2c_subdev_set_name()`, `v4l2_i2c_subdev_unregister()`, `v4l2_i2c_new_subdev_board()`, `v4l2_i2c_new_subdev()`, `v4l2_i2c_subdev_addr()`, `v4l2_i2c_tuner_addrs()`.
- Dependencies: Linux I2C core, firmware-node presence checks, module loading (`request_module()` / `try_module_get()`), and `__v4l2_device_register_subdev()`.
- Integration role: bridge drivers can create/register legacy I2C subdevs with minimal boilerplate and avoid duplicating common module-ref and naming logic.
- Risks: explicit unregister is intentionally skipped for DT/ACPI-described devices because the helper did not create them; mixing dynamically created and firmware-created clients requires understanding that distinction.
- Study notes: `v4l2_i2c_new_subdev_board()` front-loads module loading before client creation specifically to avoid delayed driver binding races.

## `sources/bpf-next/drivers/media/v4l2-core/v4l2-ioctl.c`
- Purpose: central V4L2 ioctl dispatcher, sanitizer, compat marshaller, debug printer, and emulation layer for common ioctl behaviors.
- Important symbols: `v4l2_ioctls[]` metadata table, `__video_do_ioctl()`, `video_usercopy()`, `video_ioctl2()`, `check_fmt()`, `v4l_sanitize_format()`, `check_ext_ctrls()`, `check_array_args()`, `v4l2_translate_cmd()`, many `v4l_*` per-ioctl adapters.
- Dependencies: V4L2 core, control framework, vb2, mem2mem, media controller, compat translation helpers, tracepoints, and `video_device` lock/queue/request infrastructure.
- Integration role: almost every V4L2 device node flows through this file for ioctl ABI handling; it normalizes user input, selects locks, validates capabilities, emulates legacy APIs on top of newer ones, and copies variable-length payloads safely.
- Risks: correctness depends heavily on `v4l2_ioctls[]` flags and per-ioctl clearing rules; mistakes there become ABI bugs. Multi-plane buffers, EDID blobs, ext-controls, and subdev routing all use special array-copy paths. Drivers also receive remapped selection buffer types, so they must not assume `_MPLANE` reaches them unchanged.
- Study notes: good entry points are `video_usercopy()` for user/kernel marshalling, `__video_do_ioctl()` for lock/prio/dispatch flow, and `v4l_enum_fmt()` / `v4l_[gs]_*` helpers for policy decisions layered above driver callbacks.

## `sources/bpf-next/drivers/media/v4l2-core/v4l2-isp.c`
- Purpose: generic validator for V4L2 ISP parameters/statistics buffers, currently focused on buffer size, version, per-block type, flags, and layout consistency.
- Important symbols: `v4l2_isp_params_validate_buffer_size()` and `v4l2_isp_params_validate_buffer()`.
- Dependencies: `media/v4l2-isp.h` buffer/block layouts, `vb2_get_plane_payload()`, and device debug logging.
- Integration role: shared validation helper for drivers using the new generic ISP parameter format instead of open-coding header/block checks.
- Risks: validation is structural only; it does not validate semantic contents of block payloads. Only plane 0 is examined, and accepted versions are explicitly limited to V0/V1 for compatibility with early adopters.
- Study notes: disabling a block is special-cased to allow a header-only block (`sizeof(*block)`), while normal enabled blocks must exactly match the size supplied by the caller’s `type_info[]` table.
