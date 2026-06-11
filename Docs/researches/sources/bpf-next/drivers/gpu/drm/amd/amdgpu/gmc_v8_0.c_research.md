# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/gmc_v8_0.c

Source group: `group-001347-bb199053667e`
Grouped report: `Docs/researches/groups/group-001347-bb199053667e_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/gmc_v8_0.c`
- Purpose/integration: VI-family GMC implementation for Tonga/Fiji/Polaris/Carrizo/Stoney/Vegam. It mirrors v7 responsibilities but adds per-ASIC microcode paths, SR-IOV awareness, executable PTE support, and some newer clock-gating state reporting.
- Important symbols/config: firmware names include `tonga_mc.bin`, `polaris*_mc.bin`; ASIC-specific golden register sequences; two MC ucode loaders (`gmc_v8_0_tonga_mc_load_microcode`, `gmc_v8_0_polaris_mc_load_microcode`); `gmc_v8_0_gart_init` sets `gart_pte_flags = AMDGPU_PTE_EXECUTABLE`; fault handling can print task info; SR-IOV paths skip or alter register programming.
- Dependencies: same AMDGPU VM/GART/BO/IRQ framework as v7, plus SR-IOV helpers (`amdgpu_sriov_bios`, `amdgpu_sriov_vf`), and per-IP helpers for MMIO and task attribution.
- Risks/study notes: Polaris12 firmware selection depends on a magic IO debug register value; SR-IOV VF mode cannot decode full VM fault state. Fiji has custom MGCG/LS programming while most other ASICs only expose limited clock-gating control here. `gmc_v8_0_wait_for_idle` checks `VMC1_BUSY`, unlike v7.
