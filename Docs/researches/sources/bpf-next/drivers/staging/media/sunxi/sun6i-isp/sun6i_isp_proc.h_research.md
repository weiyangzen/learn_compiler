# Research: sources/bpf-next/drivers/staging/media/sunxi/sun6i-isp/sun6i_isp_proc.h

Source group: `group-003341-a074012132e2`
Grouped report: `Docs/researches/groups/group-003341-a074012132e2_research.md`

## `sources/bpf-next/drivers/staging/media/sunxi/sun6i-isp/sun6i_isp_proc.h`
Purpose: public internal header for the Sun6i ISP “proc” V4L2 subdevice, defining pad topology, source tracking, format descriptors, and setup/cleanup entry points.

- Important symbols: `SUN6I_ISP_PROC_NAME`; `enum sun6i_isp_proc_pad` defines CSI sink, params sink, and source pads; `struct sun6i_isp_proc_format` maps media-bus code to hardware input format/YUV sequencing; `struct sun6i_isp_proc` embeds `v4l2_subdev`, `media_pad[3]`, async notifier, current `v4l2_mbus_framefmt`, lock, and two source slots (`source_csi0`, `source_csi1`).
- Dependencies: V4L2 subdevice/media-controller APIs via `<media/v4l2-device.h>` and `<media/v4l2-fwnode.h>`; opaque dependency on `struct sun6i_isp_device`.
- Integration role: this is the contract between the ISP core and the processing-node implementation; helpers expose dimensions, format lookup, and proc lifecycle.
- Risks: the header fixes pad indices and hardcodes two CSI sources, so ABI within the driver depends on those constants staying consistent with implementation and DT graph assumptions.
- Study notes: the `source_*` and `async_subdev` structs show that link discovery is async/fwnode-driven, not statically wired.
