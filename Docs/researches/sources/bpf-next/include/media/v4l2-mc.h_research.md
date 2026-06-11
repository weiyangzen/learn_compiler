# Research: sources/bpf-next/include/media/v4l2-mc.h

Source group: `group-003828-587113e91beb`
Grouped report: `Docs/researches/groups/group-003828-587113e91beb_research.md`

## `sources/bpf-next/include/media/v4l2-mc.h`
- Purpose/integration: Media Controller helpers around V4L2 devices/subdevices: graph creation, media source enable/disable, fwnode-based link creation, and deprecated pipeline power-management helpers.
- Key symbols/deps: `v4l2_mc_create_media_graph()`, `v4l_enable_media_source()`, `v4l2_create_fwnode_links[_to_pad]()`, and `v4l2_pipeline_pm_get/put/link_notify()` are the notable entry points. Depends on `media-device.h`, `v4l2-dev.h`, `v4l2-subdev.h`, and MC config gating via `CONFIG_MEDIA_CONTROLLER`.
- Risks/study notes: several APIs are explicitly deprecated in favor of runtime PM on subdevs; that warning should shape any modern driver study. The automatic graph builder is intentionally PC-centric and hides internal camera topology, so it is unsuitable as a generic camera-graph model.
