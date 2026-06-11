# Research: sources/bpf-next/drivers/gpu/drm/amd/pm/swsmu/smu11/vangogh_ppt.h

Source group: `group-001603-8b522ff4a4dc`
Grouped report: `Docs/researches/groups/group-001603-8b522ff4a4dc_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/pm/swsmu/smu11/vangogh_ppt.h`
- Purpose: minimal Vangogh public header exposing `vangogh_set_ppt_funcs` and defining hardcoded UMD pstate constants plus RLC power status values.
- Important symbols: `vangogh_set_ppt_funcs`, `VANGOGH_UMD_PSTATE_STANDARD_*`, `VANGOGH_UMD_PSTATE_PEAK_*`, `VANGOGH_UMD_PSTATE_MIN_SCLK_*`, `VANGOGH_UMD_PSTATE_MIN_MCLK_*`, `RLC_STATUS_OFF`, `RLC_STATUS_NORMAL`.
- Configuration role: these constants feed user-mode/profile clock selection logic in `vangogh_ppt.c`, especially emitted clock levels and performance mode handling.
- Dependencies: requires `struct smu_context` declaration from included headers elsewhere; no local includes beyond the include guard.
- Integration role: header companion for the Vangogh `ppt_funcs` implementation.
- Risks: values are static MHz/message encodings, so mismatches with firmware expectations would directly affect DPM/profile behavior.
- Study notes: useful as a quick reference for the fixed “standard/peak/min” policy targets used in Vangogh profile code.
