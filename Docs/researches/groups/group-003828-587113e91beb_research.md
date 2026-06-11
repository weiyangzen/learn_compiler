## `sources/bpf-next/include/media/v4l2-ctrls.h`
- Purpose/integration: core V4L2 control framework API. It defines the control object model (`v4l2_ctrl`, `v4l2_ctrl_handler`, `v4l2_ctrl_ref`, `v4l2_ctrl_config`), driver callbacks, helper constructors, ioctl helpers, event/request plumbing, and lock-wrapped setters/getters used by drivers and subdevs.
- Key symbols/deps: `union v4l2_ctrl_ptr` is the typed payload bridge for scalar, string, array, and codec/stateless compound controls; `v4l2_ctrl_ops` handles runtime get/try/set, while `v4l2_ctrl_type_ops` abstracts per-type compare/init/validate/log. Depends on `videodev2.h`, `linux/list.h`, `linux/mutex.h`, and `media-request.h`; many APIs also touch `v4l2_fh`, `video_device`, events, media requests, and firmware-node properties.
- Risks/study notes: this header is concurrency-heavy and stateful. Many helpers explicitly require the handler lock already held vs. take it internally; misuse inside `s_ctrl`/`g_volatile_ctrl` can deadlock. Array/dynamic-array/request state (`p_array`, `p_req`, `new_elems`) and cluster semantics (`is_auto`, `manual_mode_value`, volatile/manual switching) are the main complexity hotspots.

## `sources/bpf-next/include/media/v4l2-dev.h`
- Purpose/integration: defines the main video node abstraction `struct video_device`, file-op shim type `v4l2_file_operations`, device registration/unregistration APIs, priority management, debugfs root access, and media-pipeline helpers for V4L2 character devices.
- Key symbols/deps: `enum vfl_devnode_type` and `enum vfl_devnode_direction` classify node kind and RX/TX/M2M role; `enum v4l2_video_device_flags` tracks registration, fh usage, compatibility quirks, and read-only subdev nodes. Depends on kernel device/fs/cdev/poll primitives plus `videodev2.h` and `media-entity.h`; `video_device` links to `v4l2_device`, `v4l2_ctrl_handler`, `vb2_queue`, and `v4l2_ioctl_ops`.
- Risks/study notes: registration assumes a zeroed `video_device`; failure paths explicitly do not call `release()`, so drivers must clean up. `v4l2_disable_ioctl()` only marks bitmap state pre-registration. Media-controller pipeline helpers are single-pad convenience wrappers, so multi-pad assumptions should not be projected onto them.

## `sources/bpf-next/include/media/v4l2-device.h`
- Purpose/integration: device-level container for bridge drivers. `struct v4l2_device` binds a parent `struct device`, optional `media_device`, shared control/prio state, and the registered subdevice list; the header also provides subdevice registration and fan-out call macros.
- Key symbols/deps: `v4l2_device_register()/unregister()/disconnect()`, subdev registration helpers, and `v4l2_device_supports_requests()` expose lifecycle and capability checks. Macros such as `v4l2_device_call_all`, `..._until_err`, and `..._has_op` iterate subdev op tables grouped by `grp_id`.
- Risks/study notes: the call macros assume subdev list stability while iterating; adding/removing subdevs concurrently is unsafe. Error folding treats `-ENOIOCTLCMD` specially as “not implemented”, so study that convention before interpreting call-chain results.

## `sources/bpf-next/include/media/v4l2-dv-timings.h`
- Purpose/integration: helper API for digital-video timing validation, matching, enumeration, aspect-ratio derivation, EDID helpers, HDMI colorimetry decoding, and optional debugfs export of HDMI InfoFrames.
- Key symbols/deps: `v4l2_valid_dv_timings()`, `v4l2_enum_dv_timings_cap()`, `v4l2_find_dv_timings_cap()`, `v4l2_detect_cvt()`, and `v4l2_detect_gtf()` are the main capability-driven timing helpers. Depends on `videodev2.h` timing structs and `debugfs.h`; `v4l2_hdmi_colorimetry` models HDMI-derived colorspace metadata; debugfs support is gated by `CONFIG_DEBUG_FS`.
- Risks/study notes: matching APIs rely on precise pixel-clock and flag tolerances; `match_reduced_fps` and `can_reduce_fps()` encode subtle standard-specific behavior. EDID helpers manipulate raw buffers directly, so size/block-count validation matters before calling them.

## `sources/bpf-next/include/media/v4l2-event.h`
- Purpose/integration: internal V4L2 event queueing/subscription API used by video devices and subdevices. It defines the per-subscriber ring buffer representation and the functions drivers/core use to subscribe, queue, dequeue, and wake event consumers.
- Key symbols/deps: `v4l2_kevent` is the queued event record; `v4l2_subscribed_event` tracks subscriber state, queue occupancy, and optional replace/merge callbacks via `v4l2_subscribed_event_ops`. Depends on `videodev2.h`, wait queues, and forward refs to `v4l2_fh`, `video_device`, and `v4l2_subdev`.
- Risks/study notes: event coalescing semantics are customizable through `replace`/`merge`, so consumers should not assume one queued kernel event per hardware change. The flexible array `events[] __counted_by(elems)` makes allocation size correctness important in implementations.

## `sources/bpf-next/include/media/v4l2-fh.h`
- Purpose/integration: mandatory per-open-file V4L2 handle abstraction. It stores per-fd priority, control handler pointer, event subscription queues, and optional mem2mem context, and provides the standard open/add/del/exit/release lifecycle hooks.
- Key symbols/deps: `struct v4l2_fh` ties together `video_device`, `v4l2_ctrl_handler`, wait queue/event lists, and `v4l2_m2m_ctx`; `file_to_v4l2_fh()` and `v4l2_fh_is_singular_file()` are convenience wrappers. Depends on `fs.h`, lists, and `videodev2.h`.
- Risks/study notes: drivers using `v4l2_fh` must consistently pair `init`+`add` and `del`+`exit`, or event/control state leaks across closes. The header exposes that `private_data` ownership belongs to the framework; direct driver overloading would break helper assumptions.

## `sources/bpf-next/include/media/v4l2-flash-led-class.h`
- Purpose/integration: bridge between LED flash class devices and V4L2 subdevices/controls. It wraps flash or indicator LEDs in a `v4l2_flash` object with a subdev and control handler.
- Key symbols/deps: `v4l2_flash_ops` optionally customizes external strobe and intensity/brightness conversion; `v4l2_flash_config` describes entity naming, non-flash intensity constraints, fault reporting, and external strobe capability. Depends directly on `v4l2-ctrls.h` and `v4l2-subdev.h`, and indirectly on LED class types.
- Risks/study notes: the feature is compile-time optional via `CONFIG_V4L2_FLASH_LED_CLASS`; stubs return `NULL` or no-op when disabled, so callers must treat support as optional. Control/value mapping correctness depends on device-specific brightness-intensity conversion callbacks.

## `sources/bpf-next/include/media/v4l2-fwnode.h`
- Purpose/integration: firmware-node parsing library for media endpoints, bus descriptions, connectors, graph links, and device properties. It is the V4L2-facing parser for DT/ACPI graph topology and per-device metadata.
- Key symbols/deps: `v4l2_fwnode_endpoint` stores parsed bus config plus optional `link_frequencies`; `v4l2_fwnode_link` captures local/remote endpoint ownership; `v4l2_fwnode_connector` models analog/composite/svideo connectors and connector-to-device links. Depends on `fwnode.h`, lists, types, and `v4l2-mediabus.h`.
- Risks/study notes: bus-type guessing is explicitly deprecated; new code should provide/expect explicit `bus-type`. `..._alloc_parse()` allocates variable-sized data that must be released with `v4l2_fwnode_endpoint_free()`, and link parsing acquires fwnode references that must be dropped with `v4l2_fwnode_put_link()`.

## `sources/bpf-next/include/media/v4l2-h264.h`
- Purpose/integration: stateless H.264 decoder helper API for building spec-compliant reference lists from V4L2 control payloads and DPB entries.
- Key symbols/deps: `v4l2_h264_reflist_builder` caches decoded DPB metadata, current picture order count, and an unordered reflist; helpers `v4l2_h264_init_reflist_builder()`, `v4l2_h264_build_b_ref_lists()`, and `v4l2_h264_build_p_ref_list()` implement H.264 section 8.2.4 list construction. Depends on `v4l2-ctrls.h` for SPS/decode-params/control-defined DPB types.
- Risks/study notes: this header is algorithm-interface only; correctness depends on callers providing fully populated control payloads and DPB state. The fixed-size arrays follow ABI constants such as `V4L2_H264_NUM_DPB_ENTRIES` and `V4L2_H264_REF_LIST_LEN`, so callers must honor those bounds exactly.

## `sources/bpf-next/include/media/v4l2-image-sizes.h`
- Purpose/integration: simple macro catalog of common frame dimensions used by drivers or helpers that need named legacy image sizes.
- Key symbols/deps: width/height pairs for CIF/QCIF/QQCIF/QVGA/VGA/SVGA/XGA/SXGA/UXGA and HD 720/1080. No functional code and no external dependencies beyond include guards.
- Risks/study notes: purely symbolic constants; no aspect-ratio or format metadata accompanies them, so they are only safe as size literals, not as full mode descriptors.

## `sources/bpf-next/include/media/v4l2-ioctl.h`
- Purpose/integration: declares the massive `v4l2_ioctl_ops` dispatch table used by V4L2 core ioctl handling, plus common ioctl/debug helpers, compat translation APIs, and 32-bit ABI shadow structs for time-dependent layouts.
- Key symbols/deps: `v4l2_ioctl_ops` covers format, buffer, stream, tuner, controls, DV timings, EDID, event subscription, and private/default ioctls; `video_usercopy()` and `video_ioctl2()` are the core dispatch entry points; `v4l2_event_time32` and `v4l2_buffer_time32` capture legacy userspace ABI variants. Depends on fs/poll/mutex/signal/compiler headers and `videodev2.h`.
- Risks/study notes: this is ABI-sensitive. Compat helpers (`v4l2_compat_*`, translated commands, time32 ioctls) exist because userspace layout differs across arch/time_t modes; any study of ioctl behavior should track both native and compat paths. The ops table is sparse by design, so “not implemented” often means NULL callback rather than an explicit stub.

## `sources/bpf-next/include/media/v4l2-isp.h`
- Purpose/integration: helper API for the newer generic ISP parameter-buffer ABI. It validates extensible parameter buffers submitted through vb2 before drivers consume configuration blocks.
- Key symbols/deps: `v4l2_isp_params_buffer_size()` computes full struct size for variable payloads; `v4l2_isp_params_validate_buffer_size()` checks vb2/user buffer sizing first, then `v4l2_isp_params_validate_buffer()` validates each block using driver-supplied `v4l2_isp_params_block_type_info[size]`. Depends on UAPI `linux/media/v4l2-isp.h`, plus `struct device` and `struct vb2_buffer`.
- Risks/study notes: the comments explicitly require copying user-submitted data into kernel-owned memory before final validation/use to prevent post-submit mutation. This header is new and ABI-facing, so block-type tables and size checks are the primary trust boundary.

## `sources/bpf-next/include/media/v4l2-jpeg.h`
- Purpose/integration: JPEG bitstream parsing and reference-table helper header for V4L2 JPEG decoders/encoders. It models frame/scan headers, marker references, table references, and exposes a parser plus standard quant/Huffman tables.
- Key symbols/deps: `v4l2_jpeg_header` aggregates raw segment references (`sof`, `sos`, `dht`, `dqt`), parsed frame metadata, optional parsed scan/table storage, restart interval, entropy-coded-segment offset, and APP14 transform info. Depends on `linux/v4l2-controls.h` for `enum v4l2_jpeg_chroma_subsampling`.
- Risks/study notes: optional pointer fields in `v4l2_jpeg_header` must be preinitialized by the caller as documented; parsing logic can fill raw references without owning buffer memory, so lifetime of the input buffer matters. APP14 transform handling affects RGB/YCbCr/YCCK interpretation, which is easy to mishandle downstream.

## `sources/bpf-next/include/media/v4l2-mc.h`
- Purpose/integration: Media Controller helpers around V4L2 devices/subdevices: graph creation, media source enable/disable, fwnode-based link creation, and deprecated pipeline power-management helpers.
- Key symbols/deps: `v4l2_mc_create_media_graph()`, `v4l_enable_media_source()`, `v4l2_create_fwnode_links[_to_pad]()`, and `v4l2_pipeline_pm_get/put/link_notify()` are the notable entry points. Depends on `media-device.h`, `v4l2-dev.h`, `v4l2-subdev.h`, and MC config gating via `CONFIG_MEDIA_CONTROLLER`.
- Risks/study notes: several APIs are explicitly deprecated in favor of runtime PM on subdevs; that warning should shape any modern driver study. The automatic graph builder is intentionally PC-centric and hides internal camera topology, so it is unsuitable as a generic camera-graph model.

## `sources/bpf-next/include/media/v4l2-mediabus.h`
- Purpose/integration: media-bus configuration types and lightweight format conversion helpers between media-bus frame formats and V4L2 pixel formats.
- Key symbols/deps: flag definitions encode parallel and serial bus polarities/modes; `v4l2_mbus_config_{parallel,mipi_csi1,mipi_csi2}` and `v4l2_mbus_config` represent negotiated bus wiring; `enum v4l2_mbus_type` distinguishes parallel, BT.656, CSI-1/2, CCP2, and DPI. Depends on UAPI `linux/v4l2-mediabus.h` and `bitops.h`.
- Risks/study notes: the header itself warns the flag model allows contradictory bits unless callers enforce “exactly one flag per state group”; this is an important semantic hazard. CSI-2 C-PHY line order and lane polarity arrays are indexed by physical lane order, so off-by-one mistakes are easy around the clock lane slot.

## `sources/bpf-next/include/media/v4l2-mem2mem.h`
- Purpose/integration: the V4L2 memory-to-memory framework for codecs and other engines with OUTPUT and CAPTURE buffer queues. It defines the driver callback contract, per-instance context, queue bookkeeping, scheduler hooks, request helpers, and ready-list manipulation helpers.
- Key symbols/deps: `v4l2_m2m_ops` (`device_run`, optional `job_ready`, `job_abort`) drives scheduling; `v4l2_m2m_ctx` carries queue state, draining/last-buffer state, job flags, and driver private data; APIs cover queue multiplexing (`reqbufs/qbuf/dqbuf/streamon/off/mmap/poll`), scheduling (`try_schedule`, `job_finish`, `buf_done_and_job_finish`), and context/device lifetime (`init`, `ctx_init`, `get/put`, `release`). Depends heavily on `videobuf2-v4l2.h`.
- Risks/study notes: this framework encodes subtle state machines for draining, held capture buffers, and CAPTURE-not-streaming exceptions (`ignore_cap_streaming`). Drivers must use the right completion helper when `V4L2_BUF_CAP_SUPPORTS_M2M_HOLD_CAPTURE_BUF` is involved, or buffer lifetime/scheduling will be wrong.

## `sources/bpf-next/include/media/v4l2-rect.h`
- Purpose/integration: small inline geometry helper library for `struct v4l2_rect`, used by crop/compose/selection code.
- Key symbols/deps: setters/clampers (`v4l2_rect_set_*`, `v4l2_rect_map_inside`), comparisons (`same_size`, `same_position`, `equal`), geometry ops (`intersect`, `scale`, `overlap`, `enclosed`). Depends only on `videodev2.h`.
- Risks/study notes: `v4l2_rect_scale()` zeroes output when source dimensions are zero and forces horizontal results to even values with `& ~1`, which is easy to miss if studying coordinate preservation. Intersection and overlap logic use inclusive/exclusive arithmetic on `left + width` / `top + height`, so edge-touching does not count as overlap.
