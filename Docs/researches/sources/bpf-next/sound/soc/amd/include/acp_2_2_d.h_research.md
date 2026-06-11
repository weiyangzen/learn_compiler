# Research: sources/bpf-next/sound/soc/amd/include/acp_2_2_d.h

Source group: `group-004264-9f94a55703a0`
Grouped report: `Docs/researches/groups/group-004264-9f94a55703a0_research.md`

## `sources/bpf-next/sound/soc/amd/include/acp_2_2_d.h`
Purpose: register address map for AMD ACP 2.2 hardware. It is a pure constant-definition header that names MMIO offsets for the ACP DMA engine, three DSP blocks, DAGB onion/garlic buses, interrupt/status registers, scratch registers, voice-wakeup logic, memory power controls, and three I2S controller blocks.

Important symbols/configuration:
- `mmACP_DMA_*` covers 16 DMA channels with control, descriptor start/count, priority, current descriptor, transfer count, and error status registers.
- `mmACP_DSP0_*`, `mmACP_DSP1_*`, `mmACP_DSP2_*` define per-DSP cache windows, debug, reset, runstall, timer, interrupt, and timeout control.
- `mmACP_AXI2DAGB_*`, `mmACP_DAGB_*` define address translation / memory path programming and performance counters for onion and garlic paths.
- `mmACP_I2SSP_*`, `mmACP_I2SMICSP_*`, `mmACP_I2SBT_*` provide full register maps for speaker, mic/speaker, and Bluetooth I2S instances.
- Global control points include `mmACP_CONTROL`, `mmACP_STATUS`, `mmACP_SOFT_RESET`, `mmACP_EXTERNAL_INTR_*`, `mmACP_FW_STATUS`, `mmACP_TIMER*`, and scratch/power-gating registers.

Dependencies and integration role:
- Intended to be consumed with the matching bitfield headers (`acp_2_2_sh_mask.h`) and enum definitions (`acp_2_2_enum.h`) by low-level ACP drivers that do `readl`/`writel` against MMIO BARs.
- The naming convention matches Linux GPU/audio register programming style where address, mask, and enum layers are split across headers.

Risks:
- No typing or grouping abstractions; callers must know register width, access ordering, and reset semantics externally.
- Dense sequential register naming makes off-by-one channel mistakes easy, especially around repeated DMA/DSP/I2S blocks.
- Offsets are hardware-generation-specific; reuse on newer ACP revisions would be unsafe without a matching compatibility layer.

Study notes:
- Read this as the address layer only.
- The file naturally partitions into DMA, DSP, DAGB, interrupt/power, scratch/voice wakeup, then I2S sub-blocks; that is the fastest way to navigate it.
