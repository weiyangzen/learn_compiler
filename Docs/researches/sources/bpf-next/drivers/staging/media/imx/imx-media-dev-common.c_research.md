# Research: sources/bpf-next/drivers/staging/media/imx/imx-media-dev-common.c

Source group: `group-003334-0dc19af80255`
Grouped report: `Docs/researches/groups/group-003334-0dc19af80255_research.md`

## `sources/bpf-next/drivers/staging/media/imx/imx-media-dev-common.c`
- Purpose: common media-device glue shared across i.MX variants: async completion, automatic CSI2 link creation, per-pad reachable-video-device lists, control inheritance, and event fanout.
- Key symbols: `imx_media_create_csi2_links()` patches missing links from the CSI-2 receiver after all async subdevs bind; `imx_media_create_pad_vdev_lists()` builds reverse reachability from source pads to registered video nodes.
- Control/event plumbing: `imx_media_link_notify()` resets inherited control handlers before disabling links and repopulates them after enabling links by recursively walking upstream with `imx_media_inherit_controls()`. `imx_media_notify()` forwards subdev events to every reachable video device on each pad list.
- Dependencies/integration: depends on `sd->host_priv` carrying per-pad `list_head` arrays, populated by this file and consumed by event/control logic. `imx_media_probe_complete()` is the common end of async enumeration before media-device registration.
- Risks/study notes: pad-vdev reachability is recursive over graph links and assumes source-pad lists exist for every subdevice; a missing `host_priv` only warns and silently skips control/event propagation. Link notification behavior is central to dynamic graph reconfiguration and worth tracing with actual link state changes.
