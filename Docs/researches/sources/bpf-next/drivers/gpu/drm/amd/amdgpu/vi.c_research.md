# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/vi.c

Source group: `group-001367-c8fa83507eb0`
Grouped report: `Docs/researches/groups/group-001367-c8fa83507eb0_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/vi.c`

- Purpose: VI-family ASIC glue for AMDGPU. It centralizes per-chip capability tables, indirect register accessors, reset and clock helpers, PCIe/ASPM setup, common IP-block lifecycle hooks, and per-ASIC IP block composition for Topaz/Tonga/Fiji/Polaris/Carrizo/Stoney/VEGAM.
- Important symbols: `vi_query_video_codecs` selects static encode/decode capability tables by `adev->asic_type`; `vi_pcie_rreg/wreg`, `vi_smc_rreg/wreg`, `cz_smc_*`, `vi_uvd_ctx_*`, `vi_didt_*`, `vi_gc_cac_*` install indirect register backends under `adev->reg.*`; `vi_asic_funcs` binds the family-wide callbacks used by core AMDGPU; `vi_common_ip_funcs`/`vi_common_ip_block` provide the common IP block entry points; `vi_set_ip_blocks` assembles the final hardware block list.
- Dependencies/config: heavy reliance on AMDGPU core (`amdgpu_device_*`, `amdgpu_dpm_*`, `amdgpu_atombios_*`, `amdgpu_ring_emit_wreg`, `amdgpu_sriov_vf`), register headers for GMC/GFX/SMU/UVD/VCE/DCE/BIF/OSS, PCI config access, and build-time feature gates such as `CONFIG_DRM_AMD_ACP` and `CONFIG_DRM_AMD_DC`.
- Integration role: this is the architectural switchboard for VI. Early init sets per-bus register accessors and power-gating flags, common HW init programs “golden” register sequences and ASPM/doorbells, and `vi_set_ip_blocks` decides which memory controller, IRQ, display, UVD/VCE, ACP, and virtualization blocks are attached for a given ASIC.
- Risks: many paths are hardware-stepping sensitive and encoded as switch statements plus magic constants; wrong `external_rev_id`/clock-gating flags can misprogram power features; reset and clock-change paths poll with timeouts and can silently fail into `-ETIMEDOUT`; the allowed-register whitelist in `vi_read_register` is security-relevant because it gates debug/user register reads.
- Study notes: track three clusters separately when reading: capability tables and static data, low-level register plumbing, and common-IP lifecycle. `vi_common_early_init` and `vi_set_ip_blocks` are the highest-value entry points for understanding how the family is wired into AMDGPU.
