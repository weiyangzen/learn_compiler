# Research: sources/bpf-next/drivers/gpu/drm/nouveau/include/nvhw/class/clc37a.h

Source group: `group-001731-899e9ac36c0b`
Grouped report: `Docs/researches/groups/group-001731-899e9ac36c0b_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvhw/class/clc37a.h`
- Purpose: tiny header for an update method plus cursor hotspot output coordinates.
- Important symbols: `NVC37A_UPDATE` is a bare update trigger; `NVC37A_SET_CURSOR_HOT_SPOT_POINT_OUT(b)` writes X/Y output hotspot coordinates.
- Dependencies/configuration: no direct dependencies; the indexed `b` suggests multiple cursor instances or outputs managed externally.
- Integration role: likely a very small helper class in the display stack for cursor position/output programming.
- Risks/study notes: minimal header, so meaning must come from surrounding class usage. The main risk is assuming more behavior than is actually defined here.
