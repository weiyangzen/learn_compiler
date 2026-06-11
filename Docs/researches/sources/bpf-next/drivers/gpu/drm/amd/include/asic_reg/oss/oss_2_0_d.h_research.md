# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/oss/oss_2_0_d.h

Source group: `group-001512-4920b0a0eb3d`
Grouped report: `Docs/researches/groups/group-001512-4920b0a0eb3d_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/oss/oss_2_0_d.h`
- Purpose: register-address map for AMD OSS 2.0. Like the 1.0 counterpart, it is a generated-style macro catalog with no executable code.
- Important symbols: `mmIH_VMID_{0..15}_LUT` adds VMID/PASID-related interrupt lookup registers; `mmSDMA0_*` and `mmSDMA1_*` define full SDMA microcode, ring, IB, context, watermark, and power-gating blocks; `mmXDMA_*` adds master/slave/channel/pipe registers; existing `mmIH_*`, `mmSEM_*`, `mmSRBM_*`, `mmHDP_*`, `mmCC_*`, and `ixCLIENT*` families remain.
- Dependencies/configuration: pairs with `oss_2_0_sh_mask.h`; intended for code that selects the OSS 2.0 register layout at compile time. Many registers are organized as repeated per-engine/per-pipe aliases, so consumers must pick the right base/channel.
- Integration role: this header expands the hardware contract substantially over OSS 1.0, especially for SDMA and XDMA programming, power gating, context switching, and interrupt virtualization support.
- Risks: repeated alias definitions (`mmXDMA_*` plus `mmMDMA_PIPE*_*`, `mmSDMA_CHANNEL*_*`) increase the chance of mixing generic and per-instance views incorrectly. The amount of replicated SDMA ring/IB state means off-by-one engine or queue selection bugs are plausible. High/low address split registers remain a common footgun.
- Study notes: OSS 2.0 is much richer than 1.0. The main additions visible here are VMID LUTs, dual SDMA engines with multiple queues (`GFX`, `RLC0`, `RLC1`), and explicit XDMA master/slave plumbing.
