# Research: sources/bpf-next/drivers/media/v4l2-core/v4l2-mc.c

Source group: `group-002273-df6befc6695c`
Grouped report: `Docs/researches/groups/group-002273-df6befc6695c_research.md`

## `sources/bpf-next/drivers/media/v4l2-core/v4l2-mc.c`
Purpose: V4L2 media-controller glue for building simple media graphs, creating firmware-node links, and managing pipeline power/use counts.

Important symbols/configuration:
- `v4l2_mc_create_media_graph()` auto-wires common analog/webcam topologies by `media_entity.function`.
- Source control helpers: `v4l_enable_media_source`, `v4l_disable_media_source`, `v4l_vb2q_enable_media_source`.
- Firmware graph helpers: `v4l2_create_fwnode_links_to_pad`, `v4l2_create_fwnode_links`.
- Pipeline PM core: `pipeline_pm_use_count`, `pipeline_pm_power_one`, `pipeline_pm_power`, `v4l2_pipeline_pm_get/put`, `v4l2_pipeline_link_notify`.

Dependencies/integration:
- Relies on media-controller core (`media_device`, `media_entity`, `media_graph`, pad/link APIs), V4L2 subdev/video entity classification helpers, and vb2 queue ownership.
- `v4l2_mc_create_media_graph()` is for legacy/simple hardware models; it links tuners, IF blocks, decoders, I/O nodes, and connectors.
- Pipeline PM uses `v4l2_subdev_call(subdev, core, s_power, ...)` on subdevices based on graph traversal.

Risks:
- Auto-graph creation is heuristic and function-code driven; it is unsuitable for complex MC-centric devices and can misrepresent hardware if entity functions/pads are inconsistent.
- PM rollback is partial/manual; failures during `pipeline_pm_power()` require careful reasoning about already-updated entities.
- `v4l_enable_media_source()` converts any source-enable callback failure to `-EBUSY`, losing more specific error detail.

Study notes:
- This file is the bridge between abstract media topology and runtime power/source arbitration.
- Pay attention to pad discovery via `media_get_pad_index(..., PAD_SIGNAL_*)`; entity pad metadata accuracy is critical.
