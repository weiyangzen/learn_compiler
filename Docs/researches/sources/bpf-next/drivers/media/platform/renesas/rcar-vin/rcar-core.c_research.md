# Research: sources/bpf-next/drivers/media/platform/renesas/rcar-vin/rcar-core.c

Source group: `group-002202-7d4f2e6b5ce8`
Grouped report: `Docs/researches/groups/group-002202-7d4f2e6b5ce8_research.md`

## `sources/bpf-next/drivers/media/platform/renesas/rcar-vin/rcar-core.c`
- Purpose: top-level VIN platform driver and media-topology coordinator, including group management, async binding, CSI/ISP routing setup, controls, and suspend/resume.
- Important symbols: `rvin_group_*()` manages a singleton media-device group for all VINs; `rvin_csi2_link_notify()` enforces Gen3 CSI routing constraints and writes CHSEL indirectly via the group master; `rvin_csi2_init()` and `rvin_isp_init()` choose pipeline style; `rcar_vin_probe()` builds each VIN instance.
- Configuration/data: per-SoC `struct rvin_info` tables define model, size limits, feature flags (`nv12`, `raw10`, `use_isp`), scaler hook, and routing tables (`struct rvin_group_route`). Gen3/Gen4 IDs come from DT property `renesas,id`; older models allocate IDs from an `ida`.
- Dependencies/integration: consumes V4L2 async notifier, media controller graph APIs, runtime PM, DT graph, and helper functions from `rcar-dma.c`/`rcar-v4l2.c`. It integrates with CSI-2 or ISP subdevices and creates the media-device-wide links once all VINs/subdevices are present.
- Integration role: this file is the topology brain. It knows which upstream entities exist, how master VINs control shared routing, and when the whole group is complete enough to register subdev nodes and video devices.
- Risks: the global singleton group allocator assumes only one system-wide group. Link changes are rejected while any entity is streaming, but the routing model is still subtle and table-driven. Errors in `routes` tables or `renesas,id` values directly break graph legality.
- Study notes: start with `rcar_vin_probe()`, then `rvin_group_get()`, `rvin_group_notifier_init()`, and either `rvin_csi2_setup_links()` or `rvin_isp_setup_links()`. The route tables encode most SoC-specific topology.
