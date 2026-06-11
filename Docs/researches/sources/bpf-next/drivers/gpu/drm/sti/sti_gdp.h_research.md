# Research: sources/bpf-next/drivers/gpu/drm/sti/sti_gdp.h

Source group: `group-001805-9b73486ffa3b`
Grouped report: `Docs/researches/groups/group-001805-9b73486ffa3b_research.md`

## `sources/bpf-next/drivers/gpu/drm/sti/sti_gdp.h`
Declares `sti_gdp_create()` and exposes the need for `enum drm_plane_type` at creation time. Integration role: compositor chooses which GDP becomes primary vs overlay. Thin but important for topology.
