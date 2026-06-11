# Research: sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/hwmgr/vega10_baco.h

Source group: `group-001588-dcbb47527aed`
Grouped report: `Docs/researches/groups/group-001588-dcbb47527aed_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/hwmgr/vega10_baco.h`
- **Purpose:** Public declaration point for Vega10 BACO state control.
- **Important symbols/configuration:** Includes `smu9_baco.h` and declares `vega10_baco_set_state(struct pp_hwmgr *hwmgr, enum BACO_STATE state)`.
- **Dependencies:** Bound to the SMU9 BACO type definitions and the Vega10 BACO implementation.
- **Integration role:** Consumed by `vega10_hwmgr.c` to wire `.set_asic_baco_state = vega10_baco_set_state`.
- **Risks:** Minimal; it is a strict interface header.
- **Study notes:** The only difference from `tonga_baco.h` is the SMU generation include, reinforcing that BACO APIs are intentionally stable across ASIC families while backend wiring differs.
