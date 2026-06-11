# Research: sources/bpf-next/drivers/media/v4l2-core/v4l2-subdev.c

Source group: `group-002273-df6befc6695c`
Grouped report: `Docs/researches/groups/group-002273-df6befc6695c_research.md`

## `sources/bpf-next/drivers/media/v4l2-core/v4l2-subdev.c`
Purpose: main V4L2 subdevice implementation: file operations, ioctl dispatch, state allocation, pad/format validation wrappers, link validation, routing/streams API helpers, privacy LED control, and stateful stream management.

Important symbols/configuration:
- `struct v4l2_subdev_stream_config` stores per-pad/per-stream format/crop/compose/interval plus enabled state.
- Experimental streams API gate: static `v4l2_subdev_enable_streams_api` under `CONFIG_VIDEO_V4L2_SUBDEV_API`.
- File ops: `v4l2_subdev_fops`, with `subdev_open`, `subdev_close`, `subdev_ioctl`, `subdev_poll`.
- Wrapper tables: `v4l2_subdev_call_wrappers` and internal `call_*` validators for pad/video ops.
- IOCTL engine: `subdev_do_ioctl()`, including control ioctls, event ioctls, subdev pad-format/crop/selection/timings/routing/client-cap ioctls.
- State management: `__v4l2_subdev_state_alloc/free`, `__v4l2_subdev_init_finalize`, `v4l2_subdev_cleanup`, `__v4l2_subdev_state_get_*`.
- MC helpers: `v4l2_subdev_link_validate`, `v4l2_subdev_link_validate_default`, `v4l2_subdev_get_fwnode_pad_1_to_1`, `v4l2_subdev_has_pad_interdep`.
- Streams/routing helpers: `v4l2_subdev_set_routing*`, `v4l2_subdev_routing_validate`, `v4l2_subdev_enable_streams`, `v4l2_subdev_disable_streams`, `v4l2_subdev_s_stream_helper`, frame-desc passthrough helpers.
- Privacy LED helpers: `v4l2_subdev_get_privacy_led`, `v4l2_subdev_put_privacy_led`, plus automatic on/off in streaming paths.

Dependencies/integration:
- Central dependency hub for media-controller, V4L2 control/event/ioctl layers, LED class, fwnode graph, and driver-provided `struct v4l2_subdev_ops/internal_ops`.
- Supports both legacy single-stream and newer routed multi-stream subdevices.
- Uses subdev active state locking heavily; callers may pass explicit state or rely on wrapper lock acquisition.

Risks:
- Behavior is heavily compile-time gated (`CONFIG_VIDEO_V4L2_SUBDEV_API`, `CONFIG_MEDIA_CONTROLLER`, `CONFIG_COMPAT`, `CONFIG_LEDS_CLASS`), so runtime surface changes materially by config.
- Streams API remains explicitly experimental here; capability bits are masked unless the static toggle is enabled.
- Many ioctl branches silently force `stream = 0` when client lacks stream capability, which matters for mixed old/new userspace.
- `v4l2_subdev_is_streaming()` calls `v4l2_subdev_get_locked_active_state()` and iterates without an obvious unlock in this file; worth reviewing in the broader implementation contract.
- Link validation tolerates some driver bugs for compatibility, e.g. missing video-device `.link_validate()` only warns once.

Study notes:
- This is the core file for understanding modern V4L2 subdev semantics.
- Separate mental models are needed for:
  - ioctl-facing TRY vs ACTIVE state,
  - legacy `.s_stream()` vs stream-mask enable/disable,
  - per-pad legacy config arrays vs routed `stream_configs`.
