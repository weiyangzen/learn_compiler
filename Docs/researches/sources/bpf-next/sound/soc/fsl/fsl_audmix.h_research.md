# Research: sources/bpf-next/sound/soc/fsl/fsl_audmix.h

Source group: `group-004352-527924e877a5`
Grouped report: `Docs/researches/groups/group-004352-527924e877a5_research.md`

## `sources/bpf-next/sound/soc/fsl/fsl_audmix.h`
- Purpose: register definitions, bitfield helpers, format mask, and private device struct for AUDMIX.
- Important symbols: control/status/attenuation register offsets, macros such as `FSL_AUDMIX_CTR_OUTSRC(i)` and `FSL_AUDMIX_CTR_OUTCKPOL(i)`, `FSL_AUDMIX_FORMATS`, and `struct fsl_audmix`.
- Dependencies: ALSA format bit macros and kernel types; consumed by `fsl_audmix.c`.
- Integration role: hardware contract layer for the AUDMIX component and its control surface.
- Risks: macros mix raw shifts, masks, and value constructors, so callers must pass prevalidated small integers; `FSL_AUDMIX_MAX_DAIS` is 2 while the driver exposes 3 DAIs, so the constant is not a simple mirror of DAI count.
- Study notes: this header shows AUDMIX is register-light and heavily driven by bitfield programming rather than large data structures.
