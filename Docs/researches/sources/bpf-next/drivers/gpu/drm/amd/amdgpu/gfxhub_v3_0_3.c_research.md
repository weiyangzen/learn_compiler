# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/gfxhub_v3_0_3.c

Source group: `group-001346-5d70fa049aae`
Grouped report: `Docs/researches/groups/group-001346-5d70fa049aae_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/gfxhub_v3_0_3.c`
- Purpose: variant GFXHUB 3.0 backend for GC 11.0.3, with local register default constants and minor init differences from v3.0.
- Important symbols/config: `gfxhub_v3_0_3_funcs`, local `regGCVM_L2_CNTL{3,4,5}_DEFAULT`, SR-IOV early-return patterns, same invalidate/fault printing helpers as neighboring backends.
- Dependencies: GC 11.0.3 offset/mask headers, SOC15 helpers, `amdgpu_vmhub`.
- Integration role: specifically selected by `gmc_v11_0_set_gfxhub_funcs` for `IP_VERSION(11, 0, 3)`.
- Risks: near-duplicate backend increases divergence risk; updates to generic v3.0 behavior can be missed here. Unlike v3.0, there is no CP-debug no-halt tweak in fault setup.
- Study notes: this file is best read as a register-layout fork, not a conceptual redesign.
