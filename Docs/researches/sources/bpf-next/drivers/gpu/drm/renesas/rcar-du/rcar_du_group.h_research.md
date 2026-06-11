# Research: sources/bpf-next/drivers/gpu/drm/renesas/rcar-du/rcar_du_group.h

Source group: `group-001799-528ca70de204`
Grouped report: `Docs/researches/groups/group-001799-528ca70de204_research.md`

## `sources/bpf-next/drivers/gpu/drm/renesas/rcar-du/rcar_du_group.h`
- Purpose: group object definition and exported group-management API.
- Important symbols/configuration: `struct rcar_du_group` holds channel masks, CMM presence, use counts, DPTSR plane assignment state, plane array, and restart flag.
- Dependencies/integration: shared by CRTC, plane, and KMS init code.
- Risks: `use_count`, `used_crtcs`, and `need_restart` are mutable coordination fields that rely on higher-level locking/atomic sequencing rather than internal encapsulation.
- Study notes: pairs with `rcar_du_group.c`; understanding `dptsr_planes` is important for plane allocation and flicker avoidance.
