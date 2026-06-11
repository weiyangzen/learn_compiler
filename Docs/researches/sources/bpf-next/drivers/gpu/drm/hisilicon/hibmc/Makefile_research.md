# Research: sources/bpf-next/drivers/gpu/drm/hisilicon/hibmc/Makefile

Source group: `group-001643-37644019d1ee`
Grouped report: `Docs/researches/groups/group-001643-37644019d1ee_research.md`

## `sources/bpf-next/drivers/gpu/drm/hisilicon/hibmc/Makefile`
- Purpose: build composition for the Hibmc DRM driver.
- Important symbols/configuration: object list includes core DRM pieces plus DP submodule objects (`dp_aux.o`, `dp_link.o`, `dp_hw.o`, `dp_serdes.o`) and `hibmc_drm_dp.o`.
- Dependencies/integration: shows DP support is compiled into the main `hibmc-drm.o` module rather than a separate module.
- Risks: none visible; useful primarily for code navigation.
- Study notes: DP support is spread across multiple dedicated compilation units.
