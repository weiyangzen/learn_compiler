# Research: sources/bpf-next/drivers/gpu/drm/radeon/radeon_uvd.c

Source group: `group-001792-ab09d1815d36`
Grouped report: `Docs/researches/groups/group-001792-ab09d1815d36_research.md`

## `sources/bpf-next/drivers/gpu/drm/radeon/radeon_uvd.c`
Implements UVD firmware loading, backing-BO allocation, handle/session bookkeeping, command-stream validation, power-idle handling, and UPLL clock-divider helpers. Key paths are `radeon_uvd_init`/`fini`/`resume`/`suspend`, CS parsing (`radeon_uvd_cs_parse` and helpers), dummy message generation (`radeon_uvd_get_create_msg`/`get_destroy_msg`), and usage-driven clock management.

Dependencies include firmware APIs, microcode header validation, BO reserve/pin/kmap, UVD-specific packet/register constants, fences/IB scheduling, and PM hooks. Risks/study points: parser enforces 64-byte message alignment and a “message before other commands” rule, buffer relocations must not cross 256 MiB boundaries, and handle ownership is tied to `drm_file` to prevent cross-client collisions.
