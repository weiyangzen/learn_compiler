# Research: sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/hwmgr/tonga_baco.h

Source group: `group-001588-dcbb47527aed`
Grouped report: `Docs/researches/groups/group-001588-dcbb47527aed_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/hwmgr/tonga_baco.h`
- **Purpose:** Tiny interface header for Tonga BACO support; it only exposes the ASIC-specific BACO state transition entrypoint.
- **Important symbols/configuration:** Includes `smu7_baco.h`, so `struct pp_hwmgr` and `enum BACO_STATE` come from the SMU7 BACO layer. Declares `tonga_baco_set_state(struct pp_hwmgr *hwmgr, enum BACO_STATE state)`.
- **Dependencies:** Hard-coupled to the SMU7/Tonga BACO implementation model rather than generic PM code.
- **Integration role:** Lets the Tonga hwmgr bind a `set_asic_baco_state` callback without exposing implementation details in the caller.
- **Risks:** None in-file beyond ABI coupling to `smu7_baco.h`; any enum or prototype drift would break callers at compile time.
- **Study notes:** This header mirrors the Vega10 BACO header shape, suggesting a per-ASIC BACO shim pattern in `hwmgr`.
