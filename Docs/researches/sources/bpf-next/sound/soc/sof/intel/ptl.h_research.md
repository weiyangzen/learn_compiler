# Research: sources/bpf-next/sound/soc/sof/intel/ptl.h

Source group: `group-004390-f74ee12a8072`
Grouped report: `Docs/researches/groups/group-004390-f74ee12a8072_research.md`

## `sources/bpf-next/sound/soc/sof/intel/ptl.h`
- Purpose: small PTL-specific header for microphone privacy capability bit definitions and the `sof_ptl_set_ops()` declaration.
- Important symbols: `PTL_MICPVCP_DDZE_FORCED`, `PTL_MICPVCP_DDZE_ENABLED`, `PTL_MICPVCP_DDZLS_SDW`, and `PTL_MICPVCP_GET_SDW_MASK(x)`.
- Dependencies: depends on standard kernel bit macros (`BIT`, `GENMASK`) being available through includers.
- Integration role: isolates the firmware capability bitfield decoding used by `ptl.c`.
- Risks: mask/shift macros are ABI-sensitive; any firmware layout change would break interrupt mask programming.
- Study notes: this file is pure protocol metadata; pair it directly with `sof_ptl_set_mic_privacy()`.
