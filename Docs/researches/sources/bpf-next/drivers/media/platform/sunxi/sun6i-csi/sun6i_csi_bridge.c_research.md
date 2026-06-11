# Research: sources/bpf-next/drivers/media/platform/sunxi/sun6i-csi/sun6i_csi_bridge.c

Source group: `group-002217-acdf774f0321`
Grouped report: `Docs/researches/groups/group-002217-acdf774f0321_research.md`

## `sources/bpf-next/drivers/media/platform/sunxi/sun6i-csi/sun6i_csi_bridge.c`
Implements the Sun6i CSI bridge subdevice between external source entities and the capture node. Important symbols: large `sun6i_csi_bridge_formats[]` mapping mbus codes to CSI input modes/YUV sequences, hardware configuration helpers for parallel and MIPI CSI-2 inputs, `sun6i_csi_bridge_s_stream`, and async notifier logic that binds remote sources and creates links. Dependencies: regmap register programming, endpoint parsing, media graph link creation, capture-side helpers for output format selection, and optional ISP-owned V4L2/media devices. Risks: duplicate mbus entries exist for some UYVY codes, unsupported bus widths/types degrade to warnings, and source selection prefers parallel over MIPI when both exist. Study note: this file is the format/polarity translation layer from media-bus semantics into CSI register fields.
