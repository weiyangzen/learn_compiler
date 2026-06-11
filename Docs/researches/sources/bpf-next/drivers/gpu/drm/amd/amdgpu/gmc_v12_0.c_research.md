# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/gmc_v12_0.c

Source group: `group-001346-5d70fa049aae`
Grouped report: `Docs/researches/groups/group-001346-5d70fa049aae_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/gmc_v12_0.c`
- Purpose: GMC v12 driver block for gfx12-era devices, including XGMI-to-CPU handling, MES-assisted PASID invalidation, optional `pdb0` system-VM setup, and new gfx12 PTE/PDE encoding.
- Important symbols/config: `gmc_v12_0_ip_funcs`, `gmc_v12_0_gmc_funcs`, `gmc_v12_0_flush_vm_hub`, `gmc_v12_0_get_vm_pde`, `gmc_v12_0_get_vm_pte`, `gmc_v12_0_get_dcc_alignment`, `amdgpu_gmc_is_pdb0_enabled`.
- Dependencies: gfxhub v12.0/v12.1, mmhub v4.1/v4.2, athub v4.1, UMC v8.14, SOC24/SOC21 IDs, MES invalidate API, XGMI and PDB0 helpers, ACPI memory-range init for 12.1.
- Integration role: picks either native v12.0 behavior or delegated v12.1-specific GMC hooks, initializes VRAM/GART placement, registers VM fault and retry interrupts, and coordinates mmhub-led GART enable.
- Risks: multiple architecture branches exist inside one file: plain gfx12, gfx12.1, SR-IOV, host-XGMI, and PDB0 system VM. The page-table encoding changes materially from earlier generations, so reuse assumptions from v10/v11 are unsafe.
- Study notes: this is the first file here where 57-bit VM sizing appears for 12.1 and where PASID flush may be handed to unified MES instead of direct register walking.
