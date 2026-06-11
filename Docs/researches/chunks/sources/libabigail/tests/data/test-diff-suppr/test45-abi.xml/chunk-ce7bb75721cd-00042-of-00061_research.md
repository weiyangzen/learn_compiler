## `sources/libabigail/tests/data/test-diff-suppr/test45-abi.xml`

This chunk is a partial libabigail ABI corpus XML dump for Linux V4L2/media kernel objects. It records ABI instructions, C declarations, type graphs, struct layouts, union layouts, function pointer types, exported data symbols, and exported function symbols used by ABI comparison/suppression tests.

Purpose: preserve a detailed ABI model for `drivers/media/v4l2-core/*` and related public/internal headers so libabigail tests can compare type and symbol changes. The visible data is not executable source; it is ABI metadata with stable `type-id-*` references, byte/bit sizes, offsets, visibility, file paths, source lines, and ELF symbol IDs.

Important visible symbols and structures:

- `v4l2_ioctl_ops` tail members: callback slots such as `vidioc_g_parm`, `vidioc_s_parm`, `vidioc_g_tuner`, `vidioc_s_tuner`, `vidioc_g_frequency`, `vidioc_s_frequency`, `vidioc_enum_framesizes`, `vidioc_enum_frameintervals`, DV timings, EDID, event subscription, and `vidioc_default`.
- UAPI V4L2 data structures from `include/uapi/linux/videodev2.h`: `v4l2_capability`, `v4l2_fmtdesc`, `v4l2_format`, `v4l2_pix_format`, `v4l2_pix_format_mplane`, `v4l2_window`, `v4l2_buffer`, `v4l2_plane`, `v4l2_requestbuffers`, `v4l2_create_buffers`, `v4l2_input`, `v4l2_output`, `v4l2_queryctrl`, `v4l2_query_ext_ctrl`, `v4l2_ext_controls`, `v4l2_event`, and many command/format helper structs.
- Enums: `v4l2_buf_type` and `v4l2_ctrl_type`, including compound control values `V4L2_CTRL_TYPE_U8`, `U16`, and `U32`.
- Control subsystem types from `include/media/v4l2-ctrls.h`: `v4l2_ctrl_handler`, `v4l2_ctrl_ref`, `v4l2_ctrl`, `v4l2_ctrl_ops`, `v4l2_ctrl_type_ops`, `v4l2_ctrl_config`, and `v4l2_ctrl_ptr`.
- Codec-control ABI payloads from media headers: MPEG2, FWHT, H264, and VP8 control structs, including large fixed-layout arrays for SPS/PPS, scaling matrices, prediction weights, DPB entries, and VP8 entropy/coder state.
- Event subsystem types from `include/media/v4l2-event.h`: `v4l2_subscribed_event_ops`, `v4l2_subscribed_event`, and `v4l2_kevent`.

Visible exported functions include:

- Device/video registration: `video_device_alloc`, `video_device_release`, `video_device_release_empty`, `video_devdata`, `__video_register_device`, `video_unregister_device`.
- Priority helpers: `v4l2_prio_init`, `v4l2_prio_change`, `v4l2_prio_open`, `v4l2_prio_close`, `v4l2_prio_max`, `v4l2_prio_check`.
- IOCTL helpers: `v4l2_norm_to_name`, `v4l2_video_std_frame_period`, `v4l2_video_std_construct`, `v4l_printk_ioctl`, `video_ioctl2`.
- Device/subdev lifecycle: `v4l2_device_register`, `v4l2_device_put`, `v4l2_device_set_name`, `v4l2_device_disconnect`, `v4l2_device_unregister`, `v4l2_device_register_subdev`, `v4l2_device_unregister_subdev`, `v4l2_device_register_subdev_nodes`.
- File-handle helpers: `v4l2_fh_init`, `v4l2_fh_add`, `v4l2_fh_open`, `v4l2_fh_del`, `v4l2_fh_exit`, `v4l2_fh_release`, `v4l2_fh_is_singular`.
- Event helpers: `v4l2_event_dequeue`, `v4l2_event_queue`, `v4l2_event_queue_fh`, `v4l2_event_pending`, `v4l2_event_subscribe`, `v4l2_event_unsubscribe_all`, `v4l2_event_unsubscribe`, subdev event subscription helpers.
- Control helpers: `v4l2_ctrl_get_menu`, `v4l2_ctrl_get_int_menu`, `v4l2_ctrl_get_name`, `v4l2_ctrl_fill`, `v4l2_ctrl_handler_init_class`, `v4l2_ctrl_handler_free`, `v4l2_ctrl_find`, `v4l2_ctrl_new_custom`, `v4l2_ctrl_new_std`, menu constructors, handler composition, clustering helpers. The chunk ends mid-declaration at `v4l2_ctrl_activate`.

Dependencies and integration role: this ABI XML ties together kernel V4L2 core C files with UAPI headers and internal media headers. It models how exported V4L2 symbols depend on stable struct layouts, callback signatures, pointer typedefs, anonymous unions, arrays, bitfields, and callback ops tables. In libabigail tests, this file likely acts as an input fixture for detecting or suppressing ABI differences involving Linux media/V4L2 symbols.

Risks and ABI-sensitive details:

- Layout offsets and `size-in-bits` are central. Any struct field reorder, type width change, array length change, union growth, or callback signature change would affect ABI comparison.
- Many declarations use anonymous unions/structs and unnamed `var-decl` members; tooling must preserve identity via `type-id` links rather than names alone.
- Several public UAPI structs contain reserved fields; changes to reserved storage can still alter ABI layout.
- Function pointer typedefs for `v4l2_ioctl_ops`, event ops, and control ops are heavily cross-referenced. A small signature mismatch can cascade through many `type-id` aliases.
- The chunk is partial: it starts inside a prior declaration and ends inside `v4l2-ctrls.c`, so conclusions about full XML document structure or complete symbol coverage should not be drawn from this view alone.

Study notes: read this as a graph, not as normal source. Start from each `<abi-instr path=...>` block, then map exported `<function-decl>` and `<var-decl>` entries back through their `type-id` references. For ABI debugging, the most useful anchors are `filepath`, `line`, `size-in-bits`, `layout-offset-in-bits`, and `elf-symbol-id`.
