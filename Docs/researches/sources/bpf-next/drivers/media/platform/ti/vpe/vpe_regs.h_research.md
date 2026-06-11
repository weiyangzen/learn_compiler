# Research: sources/bpf-next/drivers/media/platform/ti/vpe/vpe_regs.h

Source group: `group-002223-6165a0a38da3`
Grouped report: `Docs/researches/groups/group-002223-6165a0a38da3_research.md`

## `sources/bpf-next/drivers/media/platform/ti/vpe/vpe_regs.h`
- Purpose: register/mask header for the VPE top block, chroma upsamplers, and deinterlacer.
- Important symbols/configuration: top-level interrupt/clock/reset fields, output-format routing fields (`VPE_CLK_FORMAT_SELECT`), upsampler coefficient fields (`VPE_US*`), and DEI configuration/status bits (`VPE_DEI_*`, `VPE_EDI_*`, `VPE_FMD_*`).
- Dependencies/integration: consumed almost entirely by `vpe.c` when building shadow MMR payloads and acknowledging interrupts; offsets are also embedded into ADB header setup for VPDMA config descriptors.
- Risks/study notes: the header is flat and macro-heavy, so namespace collisions are easy; repeated `VPE_EDI_LUT*` macro names across register groups rely on identical mask/shift values rather than distinct naming.
