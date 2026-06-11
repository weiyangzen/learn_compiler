# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn401/dcn401_clk_mgr_smu_msg.h

Source group: `group-001383-5e31aad1bc10`
Grouped report: `Docs/researches/groups/group-001383-5e31aad1bc10_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn401/dcn401_clk_mgr_smu_msg.h`
- Purpose: prototype header for the DCN4.01 SMU message layer.
- Important symbols: declarations for version checks, hardmin setters, P-state toggles, CAB, WM transfer, display count, DPM queries, and UMC-channel discovery.
- Dependencies: `os_types.h`, `core_types.h`, forward declaration of `struct clk_mgr_internal`.
- Integration role: narrow API boundary between the policy-heavy clock manager and the transport-heavy SMU mailbox implementation.
- Risks: units and side effects are only documented informally by names/comments in the `.c` file; the header itself does not encode them.
- Study notes: all interfaces are phrased in terms of `clk_mgr_internal`, reinforcing that this is not a generic SMU library.
