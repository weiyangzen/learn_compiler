# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/gfxhub_v1_0.c

Source group: `group-001345-8ef4e2f15ebe`
Grouped report: `Docs/researches/groups/group-001345-8ef4e2f15ebe_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/gfxhub_v1_0.c`
- Purpose: older GFXHUB implementation for GC 9.0-era hardware, still handling VM page-table programming, GART/system aperture setup, L1/L2 enablement, VMID configuration, invalidation, and fault policy.
- Important symbols/config: exported `gfxhub_v1_0_funcs`; uses legacy `mm...` register names and default values from `gc_9_0_default.h`. Notable special cases include `pdb0_bo` support, Raven2/Renoir/Green Sardine aperture workaround, Aldebaran no-retry/XNACK handling, and borrowed `gfxhub_v1_1_get_xgmi_info`.
- Dependencies: `amdgpu`, `gfxhub_v1_0.h`, `gfxhub_v1_1.h`, GC 9.0 register/default headers, `vega10_enum.h`, `soc15_common.h`.
- Integration role: baseline VM hub backend for earlier SOC15 GPUs; its exported vtable includes `get_xgmi_info`, unlike the newer files in this set.
- Risks: hardware-specific conditionals are dense and encode multiple generations in one file; SR-IOV handling avoids some GMC writes; `translate_further` changes both page-table depth and block-size math, so address-space assumptions are subtle.
- Study notes: this file is useful as the historical template for later gfxhub versions. The clearest generation-specific branches are in `init_system_aperture_regs()`, `setup_vmid_config()`, and `gart_disable()`.
