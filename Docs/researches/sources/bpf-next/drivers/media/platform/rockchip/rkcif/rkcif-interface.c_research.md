# Research: sources/bpf-next/drivers/media/platform/rockchip/rkcif/rkcif-interface.c

Source group: `group-002206-481fb96faa74`
Grouped report: `Docs/researches/groups/group-002206-481fb96faa74_research.md`

## `sources/bpf-next/drivers/media/platform/rockchip/rkcif/rkcif-interface.c`
Purpose: implements the `rkcif` interface/crop abstraction as a V4L2 subdevice with sink/source pads, routing, format propagation, crop state, remote endpoint parsing, and stream enable/disable forwarding. Important symbols are `rkcif_interface_{set_fmt,get_sel,set_sel,set_routing}`, `rkcif_interface_enable_streams()`, `rkcif_interface_register()`, and `rkcif_interface_find_input_fmt()`.

Dependencies/integration: depends on V4L2 subdev state/routing APIs and on `struct rkcif_interface` from `rkcif-common.h`; capture backends install `set_crop` callbacks that this layer invokes before upstream streaming begins. Risks/study notes: DVP crop is treated as one global setting for all IDs, default routing is a single active route, and endpoint parsing accepts only BT656/parallel for DVP, so DT bus typing directly gates registration.
