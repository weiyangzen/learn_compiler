# Research: sources/bpf-next/drivers/media/v4l2-core/v4l2-fwnode.c

Source group: `group-002272-7d3d09e22b14`
Grouped report: `Docs/researches/groups/group-002272-7d3d09e22b14_research.md`

## `sources/bpf-next/drivers/media/v4l2-core/v4l2-fwnode.c`
- Purpose: parser and bridge layer for firmware-described media endpoints, connectors, and async subdevice references across DT/ACPI/software-node setups.
- Important symbols: bus conversion table `buses[]`, endpoint parsers for CSI-2/parallel/CSI-1, `v4l2_fwnode_endpoint_parse()`, `v4l2_fwnode_endpoint_alloc_parse()`, `v4l2_fwnode_parse_link()`, connector parsing helpers, `v4l2_fwnode_device_parse()`, `v4l2_async_register_subdev_sensor()`.
- Dependencies: generic firmware-node property API, graph API, ACPI/OF, V4L2 async notifier core, subdev privacy LED helpers, and internal subdev private header.
- Integration role: this file converts firmware graph descriptions into V4L2 media-bus configs and async connection objects, especially for camera sensors and external connectors.
- Risks: endpoint parsing has many fallback paths and “guess” modes; duplicate lane definitions can silently force default lane mapping, and `NULL` endpoint input returns `-EPROBE_DEFER` rather than a hard parse error.
- Study notes: the ACPI integer-argument reference walker is a key special case here; it resolves endpoints indirectly by descending child nodes with matching integer properties, which is materially different from DT phandle behavior.
