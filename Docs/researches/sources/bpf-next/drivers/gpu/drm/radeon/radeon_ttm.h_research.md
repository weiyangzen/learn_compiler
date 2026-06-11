# Research: sources/bpf-next/drivers/gpu/drm/radeon/radeon_ttm.h

Source group: `group-001792-ab09d1815d36`
Grouped report: `Docs/researches/groups/group-001792-ab09d1815d36_research.md`

## `sources/bpf-next/drivers/gpu/drm/radeon/radeon_ttm.h`
Minimal private header exporting `radeon_ttm_init` and `radeon_ttm_fini` for the rest of the driver. It only forward-declares `struct radeon_device`.

Its main role is boundary definition for the TTM subsystem entry points. There is no logic here; study it as the public surface of `radeon_ttm.c` within the driver.
