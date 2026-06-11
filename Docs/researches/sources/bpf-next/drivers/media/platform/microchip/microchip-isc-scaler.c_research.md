# Research: sources/bpf-next/drivers/media/platform/microchip/microchip-isc-scaler.c

Source group: `group-002191-cf99e61c89bf`
Grouped report: `Docs/researches/groups/group-002191-cf99e61c89bf_research.md`

## `sources/bpf-next/drivers/media/platform/microchip/microchip-isc-scaler.c`
Implements a V4L2 subdevice representing the ISC scaler/crop stage in the media graph. Key pieces are `isc_scaler_set_fmt()` / `get_fmt()`, mbus-code enumeration, crop reporting with `isc_scaler_g_sel()`, state init, and link creation via `isc_scaler_link()`. Dependencies are the common `struct isc_device`, media-entity and v4l2-subdev APIs, and format discovery through `isc_find_format_by_code()`. Integration role: it inserts a fixed bridge between the sensor subdevice and the ISC video node, exposing sink/source pads and constraining the source dimensions to ISC hardware max width/height. Risks/study notes: this entity mostly mirrors sink format to source and only applies bounds/crop semantics, so actual scaling hardware programming is not visible here; users should study how `ISC_VHXS_*` registers are configured elsewhere because this file chiefly models the graph and state, not the scaling coefficients.
