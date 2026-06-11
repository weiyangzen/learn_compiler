# Research: sources/bpf-next/drivers/staging/media/ipu7/ipu7-isys-subdev.c

Source group: `group-003338-2eb20bddb025`
Grouped report: `Docs/researches/groups/group-003338-2eb20bddb025_research.md`

## `sources/bpf-next/drivers/staging/media/ipu7/ipu7-isys-subdev.c`
- Purpose: generic ISYS subdevice utilities: mbus/MIPI conversion, Bayer-pattern adjustment, format propagation, routing validation, and subdev initialization.
- Important symbols: `ipu7_isys_mbus_code_to_mipi()`, `ipu7_isys_is_bayer_format()`, `ipu7_isys_convert_bayer_order()`, `ipu7_isys_subdev_set_fmt()`, and `subdev_set_routing()`.
- Dependencies: V4L2 subdev state/routing APIs, media bus format constants, MIPI CSI-2 data type constants, and `ipu7_isys_subdev` metadata.
- Integration role: reused by CSI-2 and likely other ISYS subdev-like blocks to standardize format handling and default routing.
- Risks: unsupported mbus code hits `WARN_ON(1)` and returns sentinel `0xff`; routing policy forcibly rewrites all `source_stream` values to `0`, so the driver intentionally collapses source-side stream multiplexing.
- Study notes: the default route is fixed to sink pad 0/stream 0 -> source pad 1/stream 0 with a default 4096x3072 `SGRBG10`; crop reset on format changes is important for downstream assumptions.
