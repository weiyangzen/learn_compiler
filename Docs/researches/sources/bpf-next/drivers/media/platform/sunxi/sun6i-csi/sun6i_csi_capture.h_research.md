# Research: sources/bpf-next/drivers/media/platform/sunxi/sun6i-csi/sun6i_csi_capture.h

Source group: `group-002217-acdf774f0321`
Grouped report: `Docs/researches/groups/group-002217-acdf774f0321_research.md`

## `sources/bpf-next/drivers/media/platform/sunxi/sun6i-csi/sun6i_csi_capture.h`
Capture-side declarations for Sun6i CSI. Important content: format metadata, exact pixelformat/mbus match table entries, `sun6i_csi_capture_state` with queued/pending/current/complete buffers and streaming/setup flags, and `sun6i_csi_capture` containing video device, queue, lock, pad, and current format. Study note: `#undef current` avoids macro collision with the `current` field name, which signals kernel-namespace friction.
