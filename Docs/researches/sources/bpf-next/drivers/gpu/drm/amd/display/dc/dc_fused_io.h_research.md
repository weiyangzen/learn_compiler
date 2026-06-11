# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dc_fused_io.h

Source group: `group-001388-0f00c2b87912`
Grouped report: `Docs/researches/groups/group-001388-0f00c2b87912_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dc_fused_io.h`
- Purpose: public declarations for the fused I/O helpers.
- Important symbols/config: two exported entry points, `dm_atomic_write_poll_read_i2c` and `dm_atomic_write_poll_read_aux`, operating on `struct dc_link` plus `mod_hdcp` op descriptors.
- Dependencies/integration/risk: includes `dc.h` and `mod_hdcp.h`, so it is meant for higher-level link/HDCP orchestration. Study note: the interface is intentionally specialized rather than general DMUB command submission.
