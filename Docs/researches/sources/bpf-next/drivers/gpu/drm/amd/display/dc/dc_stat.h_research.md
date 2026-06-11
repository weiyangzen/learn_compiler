# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dc_stat.h

Source group: `group-001388-0f00c2b87912`
Grouped report: `Docs/researches/groups/group-001388-0f00c2b87912_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dc_stat.h`
- Purpose: lock-light DC statistics/DMUB notification interface.
- Important symbols/config: `dc_stat_get_dmub_notification` and `dc_stat_get_dmub_dataout`; comment explicitly says these run without DAL/DC locks.
- Dependencies/integration/risk: depends on `dc.h` and `dmub/dmub_srv.h`; it is a narrow read-only path for external status polling. Risk is concurrency sensitivity: only specially designated variables are safe to touch.
