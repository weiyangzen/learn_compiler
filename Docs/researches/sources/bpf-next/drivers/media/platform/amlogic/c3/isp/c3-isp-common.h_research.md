# Research: sources/bpf-next/drivers/media/platform/amlogic/c3/isp/c3-isp-common.h

Source group: `group-002178-e6c32a8b4adf`
Grouped report: `Docs/researches/groups/group-002178-e6c32a8b4adf_research.md`

## `sources/bpf-next/drivers/media/platform/amlogic/c3/isp/c3-isp-common.h`
- Shared type and constant header for the C3 ISP driver family.
- Defines pipeline topology enums for core pads, resizers, capture devices, and plane indices, plus image bounds and DMA alignment constants.
- Key shared structs:
  - `c3_isp_device` is the top-level device object with clocks, media/v4l2 state, subdevices, and video nodes.
  - `c3_isp_core`, `c3_isp_resizer`, `c3_isp_capture`, `c3_isp_stats`, and `c3_isp_params` model each pipeline block/node.
  - Buffer wrapper structs (`c3_isp_cap_buffer`, `c3_isp_stats_buffer`, `c3_isp_params_buffer`, `c3_isp_dummy_buffer`) bind VB2 state to DMA or scratch state.
- Integration role: provides the shared in-memory contract across `c3-isp-*.c` files.
- Study note: the header makes the driver architecture clear: one platform device owns a media graph with subdev nodes plus three capture outputs, one stats node, and one params node.
