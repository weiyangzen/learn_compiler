# Research: sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/smumgr/Makefile

Source group: `group-001594-04e97ddb1075`
Grouped report: `Docs/researches/groups/group-001594-04e97ddb1075_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/smumgr/Makefile`
Purpose: Build-list fragment for the SMU manager subcomponent.

Important symbols/configuration:
- `SMU_MGR` enumerates per-family backend objects: `smu8`, `tonga`, `fiji`, `polaris10`, `iceland`, `smu7`, `vega10`, `smu10`, `ci`, `vega12`, `vegam`, `smu9`, `vega20`.
- `AMD_PP_SMUMGR` prefixes each object with `$(AMD_PP_PATH)/smumgr/`.
- `AMD_POWERPLAY_FILES += $(AMD_PP_SMUMGR)` exports the object list to the parent build.

Dependencies:
- Assumes `AMD_PP_PATH` and `AMD_POWERPLAY_FILES` are defined by upper-level make logic.

Integration role:
- This is the inclusion point that makes `ci_smumgr.c` and peers part of the PowerPlay build.

Risks:
- Backend registration is manual; missing an object here silently excludes that SMU manager.
- Ordering generally should not matter for objects, but consistency helps when correlating backend availability.

Study notes:
- Useful for scoping the architecture: one generic interface, many ASIC-specific implementations.
