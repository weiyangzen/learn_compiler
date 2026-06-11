## `sources/libabigail/tests/data/test-diff-suppr/test46-PR25128-new.xml`

Partial ABIXML corpus for a libabigail `test-diff-suppr` fixture. This chunk records ABI declarations for Android common-kernel V4L2/media code, mostly generated from `drivers/media/v4l2-core/*` and related kernel headers. It is the “new” side of a diff test, so the important content is symbol/type identity, layout, offsets, sizes, and exported function signatures rather than executable logic.

Important visible ABI areas:

- `v4l2-dev.c`: exported device lifecycle and priority APIs: `video_device_alloc`, `video_device_release`, `video_device_release_empty`, `video_devdata`, `v4l2_prio_init/change/open/close/max/check`, `__video_register_device`, `video_unregister_device`.
- `v4l2-ioctl.c`: exported ioctl/name helpers and tables: `v4l2_field_names`, `v4l2_type_names`, `v4l2_norm_to_name`, `v4l2_video_std_frame_period`, `v4l2_video_std_construct`, `v4l_printk_ioctl`, `video_ioctl2`.
- `v4l2-device.c`: exported V4L2 device/subdevice management APIs: `v4l2_device_register`, `v4l2_device_put`, `v4l2_device_set_name`, `v4l2_device_disconnect`, `v4l2_device_unregister`, `v4l2_device_register_subdev`, `v4l2_device_register_subdev_nodes`, `v4l2_device_unregister_subdev`.
- `v4l2-fh.c`: exported file-handle lifecycle helpers: `v4l2_fh_init`, `v4l2_fh_add`, `v4l2_fh_open`, `v4l2_fh_del`, `v4l2_fh_exit`, `v4l2_fh_release`, `v4l2_fh_is_singular`.
- `v4l2-event.c`: event ABI begins here with `v4l2_event_dequeue`, `v4l2_event_queue`, `v4l2_event_queue_fh`, `v4l2_event_pending`, and a truncated `v4l2_event_subscribe`.

Major type coverage includes UAPI structs from `include/uapi/linux/videodev2.h`: buffer formats, planes, controls, inputs/outputs, frame sizes/intervals, events, stream parameters, and enums such as `v4l2_buf_type` and `v4l2_ctrl_type`. Kernel-internal media control types are also visible from `include/media/v4l2-ctrls.h`, plus codec control payloads from `mpeg2-ctrls.h`, `h264-ctrls.h`, `vp8-ctrls.h`, and `fwht-ctrls.h`.

Dependencies are represented through `type-id-*` references and include kernel file/device/module pointers, list structures, mutexes, media entity/device declarations, V4L2 subdev/file-handle/device structs, and many anonymous unions used to preserve C ABI layout. Pointer size and `abi-instr` address size are 64-bit throughout this chunk.

Integration role: this fixture lets libabigail compare a captured kernel ABI graph across versions, including exported ELF symbols, function prototypes, struct sizes, member offsets, anonymous unions, array dimensions, enum values, and callback function pointer signatures. It is especially relevant for suppression behavior because V4L2 exposes many large structs with reserved fields, anonymous unions, generated type IDs, and deeply nested codec payloads.

Risks and study notes:

- Do not treat `type-id-*` numbers as stable semantic names; they are local graph identifiers.
- ABI-sensitive fields here include exact bit offsets, reserved padding arrays, anonymous union sizes, and enum numeric values.
- Many structs are UAPI-facing, so layout drift is significant even when source-level changes look minor.
- The chunk starts mid-XML and ends mid-declaration, so document structure and the full `v4l2_event_subscribe` signature are not fully visible here.
