## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/uvd_v3_1.c`
- SI-era UVD 3.1 decode IP implementation: defines `amdgpu_ring_funcs`, `amdgpu_irq_src_funcs`, and `amd_ip_funcs`; key routines are `uvd_v3_1_set_dcm`, `uvd_v3_1_mc_resume`, `uvd_v3_1_fw_validate`, `uvd_v3_1_start/stop`, plus ring helpers for IB/fence/NOP/test.
- Integrates with `amdgpu_uvd_*` common helpers, legacy IRQ source `124`, `sid.h`/`uvd_3_1_*` register definitions, and DPM/clock helpers; `sw_init` creates a single `"uvd"` ring and extracts `adev->uvd.keyselect` from the loaded firmware buffer before `hw_init` validates firmware and programs semaphore timeout registers.
- Risks/study notes: firmware key parsing uses fixed offsets and opaque blob layout; clock/power gating setters and IRQ state setter are stubbed; many magic register values/timeouts make bring-up fragile and generation-specific.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/uvd_v3_1.h`
- Thin declaration header exporting `uvd_v3_1_ip_block`; its only integration role is letting core AMDGPU code register/select this UVD generation.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/uvd_v4_2.c`
- CIK UVD 4.2 implementation, structurally close to v3.1: same single decode ring model, same basic `start/stop`, MC programming, fence/IB emission, and mgcg/DCM helpers, but without the explicit firmware key-validation path.
- `early_init` hard-fails when `!amdgpu_dpm`, so this generation assumes DPM is required to ungate UVD; `sw_init` registers legacy IRQ `124`, builds one `"uvd"` ring, and `set_powergating_state` is the first visible UVD path here that actually touches PGFSM/SMC state when DPM is off.
- Risks/study notes: `set_interrupt_state` and `set_clockgating_state` are TODO/no-op, register programming still relies on hard-coded literals, and behavior differences from v3.1 are subtle enough that regressions are easy when backporting.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/uvd_v4_2.h`
- Declares `uvd_v4_2_ip_block` for the AMDGPU IP block registry; no local logic or configuration beyond ABI exposure.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/uvd_v5_0.c`
- VI UVD 5.0 decode driver: keeps one decode ring but switches to 64-bit BAR-style MC/ring/IB programming (`mmUVD_LMI_*_64BIT_BAR_*`), adds richer clock-gating helpers, and resets more subblocks in `uvd_v5_0_start`.
- Integrates with common UVD helpers, `VISLANDS30_IV_SRCID_UVD_SYSTEM_MESSAGE` IRQ routing, and hw init that explicitly sets clocks, ungates, enables mgcg, tests the ring, then writes semaphore timeout controls via the ring.
- Risks/study notes: IRQ state is still TODO, stop/reset paths are heavily register-sequence dependent, and this file is the transition point where later VM-mode/ENC support becomes easier but is not yet present.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/uvd_v5_0.h`
- Declares `uvd_v5_0_ip_block`; serves as the versioned attachment point for this UVD backend.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/uvd_v6_0.c`
- UVD 6.x backend adds optional UVD ENC support: `uvd_v6_0_enc_support`, two encoder rings, direct create/destroy test messages, VM-aware decode/encode ring funcs, and a fuller soft-reset pipeline with `check/pre/post_soft_reset`.
- Depends on `amdgpu_uvd_*`, VM/TLB helpers, HEVC encoder command constants, firmware version gating (`FW_1_130_16`), and legacy IRQ IDs `124/119/120`; `early_init` may disable the block via harvest fuse, while `set_ring_funcs` chooses physical vs VM decode submission based on ASIC family.
- Risks/study notes: interrupt-state programming remains TODO, IB/test messages contain opaque protocol words, and support matrix depends on both ASIC type and firmware version, so feature availability is easy to misread.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/uvd_v6_0.h`
- Exports `uvd_v6_0_ip_block`, `uvd_v6_2_ip_block`, and `uvd_v6_3_ip_block`; the shared `.c` file implements all three revisions.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/uvd_v7_0.c`
- SOC15 UVD 7.0 backend: multi-instance decode (`inst[]`), VM-only decode/encode rings, per-instance `me` routing, register-offset patching for nonzero instances, SR-IOV/MMSCH startup, and doorbell-backed encoder wptrs for VFs.
- Integrates with SOC15 register macros, per-instance IRQ client IDs, PSP firmware bookkeeping, MM scheduler tables, virtualization helpers, and harvest logic (notably Vega20 dual-instance handling); `hw_init` chooses `uvd_v7_0_start` or `uvd_v7_0_sriov_start` and then tests decode/encode rings per active instance.
- Risks/study notes: SR-IOV path is much more complex than bare-metal start, IRQ/clkgating state setters are mostly stubs, and instance/harvest offset handling is a prime area for subtle submission or interrupt-routing bugs.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/uvd_v7_0.h`
- Declares `uvd_v7_0_ip_block`; this header mainly exposes the SOC15 UVD version to the central IP block tables.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/vce_v1_0.c`
- First-gen VCE encode backend with two rings, explicit firmware-signature loading (`vce_v1_0_load_fw_signature`), FW validation via `keyselect`, and a hardware workaround that forces the VCPU BO into a 32-bit GPU address via reserved GART mappings.
- Uses `amdgpu_vce_*` common ring/IB helpers, legacy IRQ `167`, low-level GART APIs, and ASIC-specific chip ID matching for Tahiti/Verde/Pitcairn; `sw_init` resumes VCE memory, injects the signature into the VCPU BO, ensures a low address, then initializes both encode rings.
- Risks/study notes: this is the most bespoke VCE generation here, with hard ASIC whitelists, fixed firmware layout assumptions, and address-space constraints that can fail independently of normal ring bring-up.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/vce_v1_0.h`
- Declares `vce_v1_0_ip_block`; no logic beyond exporting the VCE 1.0 backend symbol.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/vce_v2_0.c`
- VCE 2.0 backend keeps the two-ring model but drops the signature path, adds 40-bit BAR MC programming, and separates software versus dynamic MGCG control through `vce_v2_0_set_sw_cg`, `vce_v2_0_set_dyn_cg`, and `vce_v2_0_enable_mgcg`.
- Integrates with `amdgpu_vce_*`, legacy IRQ `167`, DPM/clock helpers, and a simpler `mc_resume`; `hw_init` sets clocks, enables MGCG, and tests both rings, while `soft_reset` toggles `SRBM_SOFT_RESET.SOFT_RESET_VCE`.
- Risks/study notes: `hw_fini` only cancels idle work and does not itself stop hardware, status polling uses coarse busy/LMI heuristics, and the gating code is still mostly opaque bitfield twiddling.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/vce_v2_0.h`
- Declares `vce_v2_0_ip_block`; this is the version tag consumed by AMDGPU core registration code.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/vce_v3_0.c`
- VCE 3.x backend adds harvested dual-instance hardware support, up to three rings (firmware-gated by `FW_52_8_3`), GRBM instance multiplexing around MMIO access, and VM-mode submission on newer ASICs with `VCE_CMD_IB_VM`/TLB flush/pipeline sync helpers.
- Integrates with `amdgpu_vce_*`, legacy VCE trap IRQ, SMU harvest fuses, and clock/power gating helpers that must run per visible instance; `sw_init` sizes memory for both instances, may reduce ring count to 2 based on firmware, and `set_ring_funcs` picks physical vs VM rings from ASIC type.
- Risks/study notes: global `GRBM_GFX_INDEX` switching guarded by `grbm_idx_mutex` is easy to misuse, busy detection/soft reset depend on vendor-specific status interpretation, and harvest plus firmware-version branching materially changes the exposed execution model.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/vce_v3_0.h`
- Declares `vce_v3_0_ip_block`, `vce_v3_1_ip_block`, and `vce_v3_4_ip_block`; all three revisions share the same implementation file and function table.
