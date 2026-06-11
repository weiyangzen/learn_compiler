# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/gmc_v7_0.c

Source group: `group-001347-bb199053667e`
Grouped report: `Docs/researches/groups/group-001347-bb199053667e_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/gmc_v7_0.c`
- Purpose/integration: implements the Southern Islands/CIK-era GMC v7 memory controller IP block lifecycle: firmware loading, MC programming, GART/VM setup, VM fault IRQ handling, soft reset, and clock-gating hooks. It registers both `gmc_v7_0_ip_block` and `gmc_v7_4_ip_block` on the same function table.
- Important symbols/config: `MODULE_FIRMWARE("amdgpu/*_mc.bin")`; ASIC-specific golden register tables; `gmc_v7_0_init_microcode` and `gmc_v7_0_mc_load_microcode`; VM hooks in `gmc_v7_0_gmc_funcs`; IRQ hooks in `gmc_v7_0_irq_funcs`; policy knobs include `amdgpu_gart_size`, `amdgpu_vm_fault_stop`, `adev->cg_flags`, `AMD_IS_APU`, `CONFIG_X86_64`, and `CONFIG_DRM_AMDGPU_CIK`.
- Dependencies: heavy use of MMIO register macros (`RREG32/WREG32`, `REG_SET_FIELD/GET_FIELD`), common memory-management helpers (`amdgpu_gart_*`, `amdgpu_vm_*`, `amdgpu_bo_*`), AtomBIOS VRAM width probing, KFD fault reporting, and IRQ framework wiring.
- Risks/study notes: much behavior is ASIC- and firmware-sensitive; many waits only warn on timeout and continue. VM/PTE support is relatively limited here: `get_vm_pte` forcibly clears executable/PRT bits, and PASID TLB flush scans only VMIDs 1..15. Soft reset blackouts MC/CPU FB access, so ordering matters when debugging hangs.
