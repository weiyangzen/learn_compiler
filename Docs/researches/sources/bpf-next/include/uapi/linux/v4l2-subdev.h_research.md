# Research: sources/bpf-next/include/uapi/linux/v4l2-subdev.h

Source group: `group-003883-1abad3ffbfa3`
Grouped report: `Docs/researches/groups/group-003883-1abad3ffbfa3_research.md`

## `sources/bpf-next/include/uapi/linux/v4l2-subdev.h`
Purpose: userspace ioctl API for V4L2 subdevices and pad/stream configuration.

- Important symbols: `enum v4l2_subdev_format_whence`, structs for format/crop/selection/frame interval/routing/client capability, route flags (`V4L2_SUBDEV_ROUTE_FL_ACTIVE`), subdev capabilities (`V4L2_SUBDEV_CAP_*`), client capability flags (`V4L2_SUBDEV_CLIENT_CAP_*`), and the `VIDIOC_SUBDEV_*` ioctl set.
- Dependencies: `linux/const.h`, `linux/ioctl.h`, `linux/types.h`, `linux/v4l2-common.h`, `linux/v4l2-mediabus.h`.
- Integration role: this is the control plane for sensor/bridge/ISP subdevices in media-controller pipelines, including pad formats, enumerations, crop/selection, frame intervals, multiplexed streams, and route tables.
- Risks: several structs carry stream-aware fields that are only honored if the client advertises capability. The old crop API is explicitly obsolete. Many arrays are reserved and must be zeroed for forward compatibility.
- Study notes: the key distinction is between negotiation-time `TRY` state and live `ACTIVE` state. Routing and stream IDs are the modern multiplexed-stream extension points.
