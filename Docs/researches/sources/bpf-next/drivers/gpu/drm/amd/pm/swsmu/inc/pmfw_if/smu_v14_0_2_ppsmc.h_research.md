# Research: sources/bpf-next/drivers/gpu/drm/amd/pm/swsmu/inc/pmfw_if/smu_v14_0_2_ppsmc.h

Source group: `group-001600-9deec17a03ca`
Grouped report: `Docs/researches/groups/group-001600-9deec17a03ca_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/pm/swsmu/inc/pmfw_if/smu_v14_0_2_ppsmc.h`
- Purpose: SMU v14.0.2 dGPU-style mailbox definition, close to v13.x but extended.
- Important symbols/config: feature mask and table transfer commands; BACO/D3; DPM; GFXOFF/VCN/JPEG; STB/OBM logging; profiling mode; GFX DCS; UMSCH; VFFLR; shadow DPM; mode3 reset; address-passing shortcuts (`SetDriverDramAddr`, `*WithAddr` transfers); voltage query and policy update.
- Dependencies: mailbox constants only.
- Integration role: mature PMFW control surface for later v14 dGPU firmware with improved profiling/logging and transfer conveniences.
- Risks: comments mark several older commands as removable, but they still occupy ABI slots. New combined-address transfer commands coexist with old high/low address setup, so callers must choose the correct path per firmware support.
- Study notes: the big change from v13 dGPU headers is expansion around tracing/profiling and richer transfer helpers.
