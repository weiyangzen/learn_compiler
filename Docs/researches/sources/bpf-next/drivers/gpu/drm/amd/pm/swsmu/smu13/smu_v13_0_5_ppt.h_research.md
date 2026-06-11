# Research: sources/bpf-next/drivers/gpu/drm/amd/pm/swsmu/smu13/smu_v13_0_5_ppt.h

Source group: `group-001605-a76134dc504a`
Grouped report: `Docs/researches/groups/group-001605-a76134dc504a_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/pm/swsmu/smu13/smu_v13_0_5_ppt.h`
- Purpose: tiny public header for the 13.0.5 PPT backend.
- Important symbols/configuration: declares `smu_v13_0_5_set_ppt_funcs(struct smu_context *smu)` and defines `SMU_13_0_5_UMD_PSTATE_GFXCLK` as `700`.
- Integration role: consumers include this header to install the 13.0.5 function table and to share the fixed intermediate GFX clock used when formatting clock levels.
- Dependencies: requires `struct smu_context` from surrounding SMU headers; otherwise standalone.
- Risks: the `700` MHz UMD pstate constant is a hard-coded policy knob with no local validation or firmware query.
- Study notes: this header is intentionally minimal; most behavior is encoded in the `.c` file and external shared headers.
