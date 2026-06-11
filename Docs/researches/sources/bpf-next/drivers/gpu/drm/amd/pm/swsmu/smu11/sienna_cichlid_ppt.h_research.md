# Research: sources/bpf-next/drivers/gpu/drm/amd/pm/swsmu/smu11/sienna_cichlid_ppt.h

Source group: `group-001602-fd73aa1e8370`
Grouped report: `Docs/researches/groups/group-001602-fd73aa1e8370_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/pm/swsmu/smu11/sienna_cichlid_ppt.h`

Purpose: header for Sienna Cichlid-family constants and the setup entry point.

Important symbols/configuration:
- `POWER_SOURCE_e` defines local AC/DC enumeration values.
- Profiling clock constants feed `sienna_cichlid_populate_umd_state_clk`: `SIENNA_CICHLID_UMD_PSTATE_PROFILING_*`, `DIMGREY_CAVEFISH_UMD_PSTATE_PROFILING_*`, `BEIGE_GOBY_UMD_PSTATE_PROFILING_*`.
- Exports `sienna_cichlid_set_ppt_funcs(struct smu_context *smu)`.

Dependencies/integration role:
- Consumed by `sienna_cichlid_ppt.c` for userspace-visible “standard” pstate selection across ASIC variants.
- This header is lightweight; most chip behavior lives in the `.c` file and shared SMU headers.

Risks:
- Constants are baked policy and variant-specific; incorrect values skew profiling/UMD state expectations without compile-time detection.
- `POWER_SOURCE_e` appears local to this header subset; its broader use is not visible here.

Study notes:
- Use this header mainly as a lookup table for pstate policy values referenced from `sienna_cichlid_populate_umd_state_clk`.
- The real architectural entry point is the single exported function that installs the Sienna-family vtable and maps.
