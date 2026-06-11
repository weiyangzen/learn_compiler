# Research: sources/bpf-next/include/media/v4l2-subdev.h

Source group: `group-003829-344f80096a55`
Grouped report: `Docs/researches/groups/group-003829-344f80096a55_research.md`

## `sources/bpf-next/include/media/v4l2-subdev.h`
- Purpose: central kernel-internal API for V4L2 sub-devices, defining operation tables, state objects, lifecycle hooks, helper macros, and stream/routing abstractions used by bridge drivers, sensors, codecs, tuners, and media-controller entities.
- Important symbols: `struct v4l2_subdev`, `struct v4l2_subdev_ops`, per-domain ops (`core`, `tuner`, `audio`, `video`, `vbi`, `ir`, `sensor`, `pad`), `struct v4l2_subdev_state`, `struct v4l2_subdev_krouting`, `struct v4l2_mbus_frame_desc`, and flags like `V4L2_SUBDEV_FL_HAS_DEVNODE`, `V4L2_SUBDEV_FL_HAS_EVENTS`, `V4L2_SUBDEV_FL_STREAMS`.
- Configuration gates: large portions are conditional on `CONFIG_MEDIA_CONTROLLER`, `CONFIG_VIDEO_V4L2_SUBDEV_API`, `CONFIG_COMPAT`, and `CONFIG_VIDEO_ADV_DEBUG`; consumers must not assume helpers/fields exist across builds.
- Integration role: sits between low-level drivers and V4L2/media core. The `v4l2_subdev_call*` macros standardize dispatch, active/try-state helpers standardize locked state access, and stream/routing helpers bridge legacy `.s_stream()` with newer per-stream pad ops.
- Risks: the API mixes deprecated and current paths (`.s_power`, `.s_stream`, `.init`, `.reset` are explicitly discouraged for new drivers); wrong lock discipline around `active_state` or stream-aware routing can produce subtle state corruption or deadlocks.
- Study notes: pay attention to the state accessor macro family (`v4l2_subdev_state_get_*`), routing validation/restriction helpers, and the fallback semantics of `v4l2_subdev_enable_streams()`/`disable_streams()` for non-stream-aware drivers.
