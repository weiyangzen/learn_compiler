# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dmub/src/Makefile

Source group: `group-001448-d09fea3756f6`
Grouped report: `Docs/researches/groups/group-001448-d09fea3756f6_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dmub/src/Makefile`
Purpose: build manifest for the DMUB service sources across ASIC generations. Important configuration is the `DMUB` object list, `AMD_DAL_DMUB = $(addprefix $(AMDDALPATH)/dmub/src/,$(DMUB))`, and appending that list into `AMD_DISPLAY_FILES`. Integration role is purely build-time wiring for the AMD display stack. Risk is manual drift: adding/removing ASIC support requires keeping this list synchronized with actual source/header coverage.
