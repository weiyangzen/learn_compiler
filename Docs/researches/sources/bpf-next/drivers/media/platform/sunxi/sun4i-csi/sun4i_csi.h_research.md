# Research: sources/bpf-next/drivers/media/platform/sunxi/sun4i-csi/sun4i_csi.h

Source group: `group-002217-acdf774f0321`
Grouped report: `Docs/researches/groups/group-002217-acdf774f0321_research.md`

## `sources/bpf-next/drivers/media/platform/sunxi/sun4i-csi/sun4i_csi.h`
Shared register map, format model, and main device state for Sun4i CSI. Important content: register offsets/bitfield macros, `enum csi_input/output/...`, pad indices, `struct sun4i_csi_format`, and `struct sun4i_csi` carrying clocks, MMIO, scratch/current buffers, media/V4L2 objects, notifier, locks, and VB2 queue state. Dependencies are Linux media core and VB2 types. Study note: this header is the ABI between `sun4i_csi.c`, DMA code, and V4L2 code; risks center on register semantics and multi-plane bookkeeping.
