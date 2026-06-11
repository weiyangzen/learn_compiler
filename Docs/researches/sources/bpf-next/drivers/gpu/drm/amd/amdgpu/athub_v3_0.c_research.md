# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/athub_v3_0.c

Source group: `group-001333-1ecd298d0a0d`
Grouped report: `Docs/researches/groups/group-001333-1ecd298d0a0d_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/athub_v3_0.c`
- ATHUB clock-gating backend for IP v3.x, with an extra abstraction layer because some versions moved the `ATHUB_MISC_CNTL` register number.
- Important symbols are `athub_v3_0_get_cg_cntl()`, `athub_v3_0_set_cg_cntl()`, and the exported set/get routines. Dependencies are generated ATHUB headers, `navi10_enum.h`, and SOC15 register access.
- Integration role: hides per-version register address differences from the common caller. Risk/study note: capability checks changed to `AMD_CG_SUPPORT_ATHUB_*` rather than MC/HDP flags, so callers need the newer flag semantics set correctly.
