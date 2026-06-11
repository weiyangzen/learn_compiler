# Research: sources/bpf-next/drivers/media/platform/nxp/imx8-isi/imx8-isi-crossbar.c

Source group: `group-002193-b775997225d0`
Grouped report: `Docs/researches/groups/group-002193-b775997225d0_research.md`

## `sources/bpf-next/drivers/media/platform/nxp/imx8-isi/imx8-isi-crossbar.c`

- Purpose: implements the ISI input crossbar as a V4L2 subdevice with routable sink/source pads and stream-aware enable/disable handling.
- Important symbols: `mxc_isi_crossbar_init()` sizes pads from platform data; `__mxc_isi_crossbar_set_routing()` enforces valid routing, including the special memory input restriction; `mxc_isi_crossbar_xlate_streams()` maps pipeline-source streams back to crossbar sinks and remote upstream pads.
- Dependencies: V4L2 subdev routing/streams APIs, media-controller links, gasket callbacks from `mxc_isi-core`, and bus-format helpers declared elsewhere.
- Integration role: routes external pixel-link inputs or the special memory input to one or more pipeline subdevices, propagates sink-pad formats to source streams, and enables/disables upstream streams while optionally configuring a hardware gasket.
- Risks: multiplexed-stream handling is intentionally incomplete, as noted by the TODO about per-stream enable counts; gasket enable requires exactly one frame-descriptor entry, so more complex upstream descriptors are rejected; `mxc_isi_crossbar_unregister()` is empty, so teardown depends on higher-level unregister flows.
- Study notes: the crossbar defaults to a 1:1 port-to-pipeline mapping; source-pad formats are read-only reflections of routed sink formats; the “memory input only to first pipeline” rule is enforced in routing validation, not by topology.
