# Research: sources/bpf-next/drivers/media/platform/sunxi/sun6i-csi/sun6i_csi_reg.h

Source group: `group-002217-acdf774f0321`
Grouped report: `Docs/researches/groups/group-002217-acdf774f0321_research.md`

## `sources/bpf-next/drivers/media/platform/sunxi/sun6i-csi/sun6i_csi_reg.h`
Register and bitfield definitions for Sun6i CSI hardware. It covers interface config, channel config, interrupt bits, FIFO addresses, sizes, and both raw/YUV input/output format encodings. Integration role: ABI layer for regmap writes in both bridge and capture code. Study note: comments note inverted positive/negative and frame/field definitions in vendor material, a key risk when auditing register programming.
