# Research: sources/bpf-next/drivers/media/platform/sunxi/sun6i-csi/sun6i_csi_bridge.h

Source group: `group-002217-acdf774f0321`
Grouped report: `Docs/researches/groups/group-002217-acdf774f0321_research.md`

## `sources/bpf-next/drivers/media/platform/sunxi/sun6i-csi/sun6i_csi_bridge.h`
Bridge-side declarations for Sun6i CSI. Important symbols: pad indices, `sun6i_csi_bridge_format`, `sun6i_csi_bridge_source`, notifier wrapper struct, and `sun6i_csi_bridge` state carrying subdev, pads, parsed endpoints, source bindings, and mbus format lock. Integration role: shared contract between core, bridge implementation, and capture validation. Study note: two possible sources are modeled explicitly: parallel and MIPI CSI-2.
