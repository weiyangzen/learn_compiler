# Research: sources/bpf-next/drivers/gpu/drm/renesas/rcar-du/rcar_du_drv.h

Source group: `group-001799-528ca70de204`
Grouped report: `Docs/researches/groups/group-001799-528ca70de204_research.md`

## `sources/bpf-next/drivers/gpu/drm/renesas/rcar-du/rcar_du_drv.h`
- Purpose: shared driver-wide definitions for features, quirks, routing, device info, device object layout, and MMIO helpers.
- Important symbols/configuration: feature bits (`RCAR_DU_FEATURE_*`), output enum, `struct rcar_du_output_routing`, `struct rcar_du_device_info`, `struct rcar_du_device`, and inline helpers `rcar_du_has()`, `rcar_du_needs()`, `rcar_du_read()/write()`.
- Dependencies/integration: central header included by most DU source files; also embeds arrays for CRTCs/groups/CMMs/VSPs/bridges in the device object.
- Risks: `struct rcar_du_device` mixes discovery-time, topology, and runtime routing state; callers must respect the feature bits before touching optional members.
- Study notes: this is the DU equivalent of a subsystem schema header; most other Renesas files become easier after reading it first.
