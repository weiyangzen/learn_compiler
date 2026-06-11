# Research: sources/bpf-next/sound/soc/intel/avs/ptl.c

Source group: `group-004359-2087305650ab`
Grouped report: `Docs/researches/groups/group-004359-2087305650ab_research.md`

## `sources/bpf-next/sound/soc/intel/avs/ptl.c`
- Purpose: Panther Lake specific DSP ops definition with PTL power-register differences layered on mostly reused MTL/LNL/ICL helpers.
- Important symbols: PTL power helpers use `MTL_REG_HfPWRCTL2` / `MTL_REG_HfPWRSTS2`; exported `avs_ptl_dsp_ops`.
- Dependencies: shared interrupt/power/logging helpers from other platform files (`avs_mtl_*`, `avs_lnl_core_stall`, `avs_icl_*`, `avs_apl_*`).
- Integration role: platform descriptor wiring for PTL hardware generation.
- Risks/study notes: file is mostly composition rather than standalone logic; the only PTL-specific behavior visible here is alternate power-gating register usage and limiting to `AVS_MAIN_CORE_MASK`.
