# Research: sources/bpf-next/drivers/gpu/drm/i915/display/intel_cmtg_regs.h

Source group: `group-001648-331e94aa6205`
Grouped report: `Docs/researches/groups/group-001648-331e94aa6205_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_cmtg_regs.h`
- Purpose: MMIO register definitions for CMTG control and clock selection.
- Important symbols/configuration: `CMTG_CLK_SEL` with separate disable masks for A/B, `TRANS_CMTG_CTL_A`, `TRANS_CMTG_CTL_B`, and `CMTG_ENABLE`.
- Integration role: used by `intel_cmtg.c` to identify whether CMTG instances are active and to disconnect/disable them during sanitize.
- Risks/study notes: this file only models the subset of register bits needed for disable flow; it is not a complete programming interface for CMTG operation.
