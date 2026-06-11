# Research: sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/hwmgr/Makefile

Source group: `group-001583-74c2ac561d3c`
Grouped report: `Docs/researches/groups/group-001583-74c2ac561d3c_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/hwmgr/Makefile`
- Purpose: kbuild list for the hardware-manager portion of PowerPlay.
- Important symbols/configuration: `HARDWARE_MGR` enumerates generic plumbing plus ASIC-specific backends (`smu7_hwmgr`, `vega10_hwmgr`, BACO helpers, PPT table processors, thermal/powertune code).
- Dependencies: appended into `AMD_POWERPLAY_FILES` through `AMD_PP_PATH`.
- Integration role: defines which hardware-manager source files participate in the PowerPlay build and shows supported ASIC generations in this subset.
- Risks: the list is the effective feature matrix; removing an object drops support silently at link/build level.
- Study notes: helpful for navigating scope. The presence of multiple `*_baco.c` files and generic helpers mirrors the separation between shared sequencing logic and ASIC-specific register tables.
