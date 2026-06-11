# Research: sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/hwmgr/smu7_dyn_defaults.h

Source group: `group-001585-3a265e9f0a8a`
Grouped report: `Docs/researches/groups/group-001585-3a265e9f0a8a_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/hwmgr/smu7_dyn_defaults.h`
- Purpose: compile-time default constants for SMU7 dynamic power-management tuning.
- Important symbols/config: default register/threshold values such as `SMU7_VOTINGRIGHTSCLIENTS_DFLT*`, `SMU7_THERMALPROTECTCOUNTER_DFLT`, `SMU7_REFERENCEDIVIDER_DFLT`, `SMU7_TARGETACTIVITY_DFLT`, `SMU7_MCLK_TARGETACTIVITY_DFLT`, `SMU7_SCLK_TARGETACTIVITY_DFLT`.
- Dependencies: none beyond inclusion.
- Integration role: parameter bank for SMU7 setup code elsewhere; centralizes magic-number defaults instead of scattering them through implementation files.
- Risks/study notes: values are opaque hardware tuning constants. Any change is effectively firmware-policy work, not ordinary refactoring.
