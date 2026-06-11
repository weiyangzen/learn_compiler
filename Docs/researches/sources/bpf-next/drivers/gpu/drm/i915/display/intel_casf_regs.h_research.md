# Research: sources/bpf-next/drivers/gpu/drm/i915/display/intel_casf_regs.h

Source group: `group-001648-331e94aa6205`
Grouped report: `Docs/researches/groups/group-001648-331e94aa6205_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_casf_regs.h`
- Purpose: register definitions for the CASF block.
- Important symbols/configuration: `SHARPNESS_CTL(pipe)` with `FILTER_EN`, `FILTER_STRENGTH_MASK`, and `FILTER_SIZE_MASK`; LUT ports `SHRPLUT_INDEX(pipe)` / `SHRPLUT_DATA(pipe)` with auto-increment support.
- Integration role: used by `intel_casf.c` to load the sharpening LUT, program filter size/strength, and address per-pipe hardware instances.
- Risks/study notes: only pipes A/B MMIO bases are defined here via `_MMIO_PIPE`; behavior for additional pipe generations is abstracted by the macro layer, not by this file itself.
