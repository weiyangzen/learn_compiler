## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/gmc_v6_0.h`
- Purpose: minimal public header for the GMC v6 IP block; it only exposes `gmc_v6_0_ip_block` for registration elsewhere.
- Important symbols/dependencies: depends on the definition of `struct amdgpu_ip_block_version` from broader AMDGPU headers; no local config or logic.
- Integration/risk/study notes: this file is purely an ABI declaration point. Any version/feature behavior must be studied in the corresponding `.c` file, which is not included here.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/gmc_v7_0.c`
- Purpose/integration: implements the Southern Islands/CIK-era GMC v7 memory controller IP block lifecycle: firmware loading, MC programming, GART/VM setup, VM fault IRQ handling, soft reset, and clock-gating hooks. It registers both `gmc_v7_0_ip_block` and `gmc_v7_4_ip_block` on the same function table.
- Important symbols/config: `MODULE_FIRMWARE("amdgpu/*_mc.bin")`; ASIC-specific golden register tables; `gmc_v7_0_init_microcode` and `gmc_v7_0_mc_load_microcode`; VM hooks in `gmc_v7_0_gmc_funcs`; IRQ hooks in `gmc_v7_0_irq_funcs`; policy knobs include `amdgpu_gart_size`, `amdgpu_vm_fault_stop`, `adev->cg_flags`, `AMD_IS_APU`, `CONFIG_X86_64`, and `CONFIG_DRM_AMDGPU_CIK`.
- Dependencies: heavy use of MMIO register macros (`RREG32/WREG32`, `REG_SET_FIELD/GET_FIELD`), common memory-management helpers (`amdgpu_gart_*`, `amdgpu_vm_*`, `amdgpu_bo_*`), AtomBIOS VRAM width probing, KFD fault reporting, and IRQ framework wiring.
- Risks/study notes: much behavior is ASIC- and firmware-sensitive; many waits only warn on timeout and continue. VM/PTE support is relatively limited here: `get_vm_pte` forcibly clears executable/PRT bits, and PASID TLB flush scans only VMIDs 1..15. Soft reset blackouts MC/CPU FB access, so ordering matters when debugging hangs.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/gmc_v7_0.h`
- Purpose: exports the v7 IP block descriptors `gmc_v7_0_ip_block` and `gmc_v7_4_ip_block`.
- Important symbols/dependencies: declaration-only header around `struct amdgpu_ip_block_version`.
- Integration/risk/study notes: version split is header-visible, but both variants share the same implementation in the visible `.c` file.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/gmc_v8_0.c`
- Purpose/integration: VI-family GMC implementation for Tonga/Fiji/Polaris/Carrizo/Stoney/Vegam. It mirrors v7 responsibilities but adds per-ASIC microcode paths, SR-IOV awareness, executable PTE support, and some newer clock-gating state reporting.
- Important symbols/config: firmware names include `tonga_mc.bin`, `polaris*_mc.bin`; ASIC-specific golden register sequences; two MC ucode loaders (`gmc_v8_0_tonga_mc_load_microcode`, `gmc_v8_0_polaris_mc_load_microcode`); `gmc_v8_0_gart_init` sets `gart_pte_flags = AMDGPU_PTE_EXECUTABLE`; fault handling can print task info; SR-IOV paths skip or alter register programming.
- Dependencies: same AMDGPU VM/GART/BO/IRQ framework as v7, plus SR-IOV helpers (`amdgpu_sriov_bios`, `amdgpu_sriov_vf`), and per-IP helpers for MMIO and task attribution.
- Risks/study notes: Polaris12 firmware selection depends on a magic IO debug register value; SR-IOV VF mode cannot decode full VM fault state. Fiji has custom MGCG/LS programming while most other ASICs only expose limited clock-gating control here. `gmc_v8_0_wait_for_idle` checks `VMC1_BUSY`, unlike v7.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/gmc_v8_0.h`
- Purpose: declaration header for `gmc_v8_0_ip_block`, `gmc_v8_1_ip_block`, and `gmc_v8_5_ip_block`.
- Important symbols/dependencies: relies on shared AMDGPU IP block type definitions.
- Integration/risk/study notes: multiple minor versions are routed to a single implementation in the visible source.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/gmc_v9_0.c`
- Purpose/integration: major SOC15-era GMC implementation spanning Vega through later multi-AID/APU variants. It coordinates GFXHUB/MMHUB/ATHUB/UMC/HDP/RAS/XGMI pieces, configures VM hubs, handles VM and ECC interrupts, chooses memory partitioning behavior, and drives modern TLB invalidation.
- Important symbols/config: large client-ID lookup tables for fault decoding; golden register sequences for MMHUB/ATHUB; `gmc_v9_0_gmc_funcs` adds `override_vm_pte_flags`, memory partition query/request hooks, and `need_reset_on_init`; `gmc_v9_0_flush_gpu_tlb` uses invalidate engines, optional semaphores, and optionally KIQ-backed register waits; DMA mask is 44 or 48 bits depending on GC IP version.
- Dependencies: deep coupling to SOC15 register access helpers, per-IP function tables (`gfxhub_v1_*`, `mmhub_v*`, `athub_v1_0`, `umc_v*`, `hdp_v4_0`, `mca_v3_0`), RAS/XGMI infrastructure, DF/SMUIO/NBIO services, KFD fast-path fault handling, and bitmap-based multi-hub topology.
- Risks/study notes: behavior is highly IP-version-specific and split across many helper IPs. Fault handling has multiple early exits for retry faults, poison/FED cases, SR-IOV, and KFD fast paths. PTE/PDE flag logic is subtle: memory type and snoop bits vary by local/remote VRAM, XGMI topology, APU NUMA locality, and `translate_further`/PDB0 mode. This file is the main place to study modern AMDGPU VM invalidation semantics and memory-partition reset triggers.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/gmc_v9_0.h`
- Purpose: public header exposing `gmc_v9_0_ip_funcs`, `gmc_v9_0_ip_block`, and `gmc_v9_0_restore_registers`.
- Important symbols/dependencies: unlike earlier headers, it exports both the full function table and a restore helper.
- Integration/risk/study notes: `gmc_v9_0_restore_registers` matters for resume flows involving saved DCE state; the header itself contains no policy.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/hdp_v4_0.c`
- Purpose/integration: HDP v4 implementation for cache invalidation, register init, clock-gating/light-sleep toggles, and HDP RAS error counting. GMC v9 explicitly wires `hdp_v4_0_ras` into its early init.
- Important symbols/config: `hdp_v4_0_invalidate_hdp`; `hdp_v4_0_update_clock_gating`; `hdp_v4_0_init_registers`; `hdp_v4_0_ras_hw_ops`; special-case register alias `mmHDP_MEM_POWER_CTRL` for Vega20 naming differences; version-specific behavior for HDP IP 4.0.x, 4.1.x, 4.4.x.
- Dependencies: uses SOC15 MMIO helpers, RAS support checks, and generic HDP flush via `amdgpu_hdp_generic_flush`.
- Risks/study notes: invalidation is disabled entirely for HDP IP `4.4.0/4.4.2/4.4.5`; clock-gating implementation changes register families by IP version; VF mode skips register programming in init. Study together with GMC init because HDP base programming depends on `adev->gmc.vram_start`.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/hdp_v4_0.h`
- Purpose: exposes `hdp_v4_0_funcs` and `hdp_v4_0_ras`.
- Important symbols/dependencies: includes `soc15_common.h`; declaration-only.
- Integration/risk/study notes: this header is the public attachment point for both functional ops and RAS hooks.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/hdp_v5_0.c`
- Purpose/integration: HDP v5 ops with explicit invalidate, medium-grain clock gating, SRAM power-mode control, and basic register init.
- Important symbols/config: `hdp_v5_0_update_mem_power_gating` sequences clock override before changing LS/DS/SD modes; `hdp_v5_0_update_medium_grain_clock_gating` toggles multiple soft-override bits; `hdp_v5_0_funcs` exports invalidate/init/gating hooks.
- Dependencies: SOC15 HDP v5 register headers and `amdgpu_ring_emit_wreg` for optional ring-based invalidate.
- Risks/study notes: only one LS/DS/SD mode is enabled at once; RC shutdown falls back to DS/LS when IPH uses SD. Ordering is critical: force clocks on, clear all gating, program desired mode, then release overrides.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/hdp_v5_0.h`
- Purpose: declaration header for `hdp_v5_0_funcs`.
- Important symbols/dependencies: no logic beyond exposing the function table.
- Integration/risk/study notes: all behavior is in the `.c`; this header simply allows ASIC-specific attachment.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/hdp_v5_2.c`
- Purpose/integration: HDP v5.2 variant emphasizing remapped MMIO flush (`KFD_MMIO_REMAP_HDP_MEM_FLUSH_CNTL`) plus updated atomic/RC power-gating control.
- Important symbols/config: `hdp_v5_2_flush_hdp`; `hdp_v5_2_update_mem_power_gating`; `hdp_v5_2_update_medium_grain_clock_gating`; exported ops omit `invalidate_hdp` and `init_registers`, unlike v5.0.
- Dependencies: uses `adev->rmmio_remap.reg_offset`, `adev->nbio.funcs->get_memsize`, SR-IOV checks, and HDP 5.2 register definitions.
- Risks/study notes: flush posting differs between VF and bare metal because reading back the remapped register is unsafe on some platforms. The missing init/invalidate ops are an important generational difference when tracing HDP behavior across ASICs.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/hdp_v5_2.h`
- Purpose: declaration header for `hdp_v5_2_funcs`.
- Important symbols/dependencies: includes SOC15 common definitions only.
- Integration/risk/study notes: interface-only; actual semantics come from the v5.2 implementation.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/hdp_v6_0.c`
- Purpose/integration: HDP v6 clock/power gating implementation; unlike v5.x it exposes only flush via `amdgpu_hdp_generic_flush` and gating-state helpers.
- Important symbols/config: `hdp_v6_0_update_clock_gating`; `hdp_v6_0_get_clockgating_state`; special-case register alias `regHDP_CLK_CNTL_V6_1` for HDP IP 6.1.0.
- Dependencies: SOC15 register helpers and HDP v6 register headers.
- Risks/study notes: no custom invalidate or init hook is present. Version `6.1.0` uses a different clock-control register offset, so register tracing must branch on `amdgpu_ip_version`.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/hdp_v6_0.h`
- Purpose: declaration header for `hdp_v6_0_funcs`.
- Important symbols/dependencies: declaration-only.
- Integration/risk/study notes: no additional ABI beyond the exported ops table.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/hdp_v7_0.c`
- Purpose/integration: HDP v7 clock/power gating implementation, structurally close to v6 but using v7 register definitions.
- Important symbols/config: `hdp_v7_0_update_clock_gating`; `hdp_v7_0_get_clockgating_state`; exported ops again rely on `amdgpu_hdp_generic_flush` and do not define invalidate/init hooks.
- Dependencies: SOC15 HDP v7 register headers and generic HDP flush support.
- Risks/study notes: keeps the same “disable everything, then enable one LS/DS/SD mode” sequencing. There is an unused `hdp_clk_cntl1` local copy, which is harmless but suggests copied-forward logic.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/hdp_v7_0.h`
- Purpose: declaration header for `hdp_v7_0_funcs`.
- Important symbols/dependencies: includes `soc15_common.h`.
- Integration/risk/study notes: simple export surface only.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/iceland_ih.c`
- Purpose/integration: VI/Iceland interrupt handler IP block. It allocates and programs IH ring buffers, enables/disables interrupt delivery, decodes 4-DWORD legacy IV entries, handles overflow recovery, and plugs into the AMDGPU IP lifecycle as `iceland_ih_ip_block`.
- Important symbols/config: `iceland_ih_irq_init`; `iceland_ih_get_wptr`; `iceland_ih_decode_iv`; `iceland_ih_set_rptr`; `iceland_ih_funcs`; uses a main 64 KiB ring plus `IH_SW_RING_SIZE` soft ring; IRQ entries are tagged with `AMDGPU_IRQ_CLIENTID_LEGACY`.
- Dependencies: common IH helpers (`amdgpu_ih_ring_init`, `amdgpu_irq_init`, IRQ domains), PCI bus mastering, OSS/BIF register headers, and SRBM status/reset bits.
- Risks/study notes: overflow handling advances `rptr` to `(wptr + 16)`, intentionally dropping overwritten vectors to recover. The decode path assumes 16-byte IV format and extracts `src_id`, `src_data[0]`, `ring_id`, `vmid`, and `pasid` only; any newer interrupt metadata format would need a different decoder.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/iceland_ih.h`
- Purpose: declaration header for `iceland_ih_ip_block`.
- Important symbols/dependencies: declaration-only around `struct amdgpu_ip_block_version`.
- Integration/risk/study notes: no logic here; all IH behavior is concentrated in `iceland_ih.c`.
