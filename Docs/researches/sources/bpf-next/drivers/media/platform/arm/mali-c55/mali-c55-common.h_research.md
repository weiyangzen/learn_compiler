# Research: sources/bpf-next/drivers/media/platform/arm/mali-c55/mali-c55-common.h

Source group: `group-002181-d1225ccabe87`
Grouped report: `Docs/researches/groups/group-002181-d1225ccabe87_research.md`

## `sources/bpf-next/drivers/media/platform/arm/mali-c55/mali-c55-common.h`
Central shared header for Mali-C55, defining device topology, subdevice/video-node state structs, enums for pads/routes/planes, and exported helper prototypes. Important structures are `struct mali_c55`, `mali_c55_isp`, `mali_c55_resizer`, `mali_c55_cap_dev`, `mali_c55_stats`, `mali_c55_params`, and `mali_c55_context`, which together describe the whole media graph and config-buffer model. Dependencies span clocks, resets, media controller, V4L2 async/subdev/ctrl APIs, and vb2. Study note: this header makes clear the driver uses a single software-managed config context today even though hardware supports ping/pong config spaces.
