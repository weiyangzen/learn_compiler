# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/gpio/dce110/hw_factory_dce110.h

Source group: `group-001420-d27adef62e20`
Grouped report: `Docs/researches/groups/group-001420-d27adef62e20_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/gpio/dce110/hw_factory_dce110.h`
Purpose: declaration header for the DCE11.0 GPIO factory initializer. Important symbol: `dal_hw_factory_dce110_init(struct hw_factory *factory)`. Integration role: minimal public entry point consumed by higher-level GPIO service/factory selection code. Study note: all substantive behavior lives in the `.c`; this header just exposes the generation hook.
