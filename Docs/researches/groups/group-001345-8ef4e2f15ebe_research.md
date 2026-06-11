## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/gfx_v9_4_3.c`
- Purpose: full GFX/compute IP implementation for GC 9.4.3-family devices, covering firmware loading, ring setup, queue bring-up/teardown, RLC control, interrupts, RAS/ACA plumbing, clock gating, CU discovery, IP state dump, and XCP/XCC partition-aware resume/suspend.
- Important symbols/config: `MODULE_FIRMWARE(...)` declares MEC/RLC blobs; `gfx_v9_4_3_ip_block`, `gfx_v9_4_3_xcp_funcs`, and `gfx_v9_4_3_ras` are the main exported integration points. Hardcoded tuning includes `GOLDEN_GB_ADDR_CONFIG`, `GFX9_MEC_HPD_SIZE`, `RLCG_UCODE_LOADING_START_ADDRESS`, queue/ring counts, firmware-version gates for cleaner shader and reset support, and XCC-local register normalization via `gfx_v9_4_3_normalize_xcc_reg_offset()`.
- Dependencies: heavily uses `amdgpu`, `amdgpu_gfx`, `soc15`, `psp`, `xcp`, `aca`, `ras`, IRQ, BO, ring, VM, and fence helpers, plus generated GC register headers and the embedded cleaner shader hex. All MMIO access is through SOC15/GC macros and ring packet builders.
- Integration role: wires device callbacks through `amd_ip_funcs`, `amdgpu_ring_funcs`, `amdgpu_irq_src_funcs`, `amdgpu_rlc_funcs`, `amdgpu_gfx_funcs`, `amdgpu_xcp_ip_funcs`, and `amdgpu_ras_block_hw_ops`. The file is the control plane for compute-only queue management on multi-XCC parts, including KIQ/KCQ reset and partition transitions.
- Risks: many timeout/poll loops and SRBM/GRBM selection sequences are state-sensitive; queue reset falls back from per-queue to per-pipe and depends on firmware capability bits; SR-IOV and PSP-loaded firmware paths diverge substantially; several comments mark TODO/incomplete areas; hardcoded firmware thresholds (`mec_fw_version >= ...`) create ABI coupling to blob revisions.
- Study notes: the most important paths are `gfx_v9_4_3_early_init()` -> microcode setup, `gfx_v9_4_3_sw_init()`/`hw_init()` -> ring and RLC bring-up, `gfx_v9_4_3_xcc_cp_resume()` -> per-XCC queue restore, the `gfx_v9_4_3_ring_funcs_*` tables -> command ABI, and the large RAS memory-id/register tables -> error decoding coverage. The repeated `regCP_MEC_ME1_HEADER_DUMP` entries in `gc_cp_reg_list_9_4_3[]` are intentional for queue dump formatting.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/gfx_v9_4_3.h`
- Purpose: tiny public header for the GC 9.4.3 IP block.
- Important symbols/config: exports `gfx_v9_4_3_ip_block` and `gfx_v9_4_3_xcp_funcs`.
- Dependencies: depends on surrounding AMDGPU type declarations; no local logic.
- Integration role: lets other AMDGPU compilation units register the IP block and XCP callbacks without including the large `.c` body.
- Risks: minimal; changes here are ABI-facing because symbol names are consumed elsewhere.
- Study notes: this header confirms the `.c` file exposes both normal IP lifecycle hooks and separate XCP partition hooks.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/gfx_v9_4_3_cleaner_shader.asm`
- Purpose: hand-written MI300 compute shader used to clear architectural state, specifically VGPRs, SGPRs, and LDS, via one or two kernel-launch modes.
- Important symbols/config: `shader main`, `asic(MI300)`, `type(CS)`, `wave_size(64)`. Control flow splits on `s0` bit 0: one path clears VGPR/LDS/lower SGPRs with `S_BARRIER`; the other starts with `s_sethalt 1` and clears remaining SGPRs. Comments explain CP/SPI launch assumptions and SGPR allocation strategy.
- Dependencies: standalone ISA source, paired with the generated hex header used by `gfx_v9_4_3.c`.
- Integration role: source of the embedded cleaner shader blob referenced when MEC firmware is new enough and cleaner-shader support is enabled.
- Risks: tightly coupled to MI300 wave/resource layout and CP setup conventions; comments explicitly rely on reserved SGPR ranges and CP-programmed `SPI_RESOURCE_RESERVE_*`; second path ends with `vcc` set to `0xee`, which is notable and should be treated as deliberate unless disproven elsewhere.
- Study notes: the opening comment is useful context for why two launches are needed; the kernel is optimized by unrolling register clears rather than using general loops.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/gfx_v9_4_3_cleaner_shader.h`
- Purpose: compiled hex form of the cleaner shader assembly for direct inclusion in the kernel driver.
- Important symbols/config: `static const u32 gfx_9_4_3_cleaner_shader_hex[]`.
- Dependencies: consumed by `gfx_v9_4_3.c` through `adev->gfx.cleaner_shader_ptr` / `cleaner_shader_size`.
- Integration role: avoids runtime shader assembly; the driver uploads this blob as firmware-like data for `PACKET3_RUN_CLEANER_SHADER`.
- Risks: any drift from the `.asm` source becomes hard to audit because the header is opaque machine code; array contents are ABI-significant.
- Study notes: verify this header against the `.asm` when reviewing cleaner-shader changes, since the driver never interprets the blob symbolically.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/gfxhub_v11_5_0.c`
- Purpose: GFXHUB/VM hub implementation for GC 11.5.0, handling page-table base programming, GART aperture setup, TLB/L2 enablement, VMID context configuration, invalidation programming, and protection-fault reporting.
- Important symbols/config: `gfxhub_client_ids[]`, `gfxhub_v11_5_0_vmhub_funcs`, and exported `gfxhub_v11_5_0_funcs`. Default cache register constants are `regGCVM_L2_CNTL3_DEFAULT`, `...4_DEFAULT`, `...5_DEFAULT`.
- Dependencies: `amdgpu`, `gfxhub_v11_5_0.h`, GC 11.5.0 register headers, `soc15_common.h`, and standard AMDGPU GMC/VM structures.
- Integration role: fills an `amdgpu_gfxhub_funcs` vtable used by higher-level VM/GART code; also initializes `adev->vmhub[AMDGPU_GFXHUB(0)]` register offsets and helper callbacks.
- Risks: SR-IOV paths intentionally skip some register programming and assume PF ownership; fault-enable logic can switch from default-page handling to crash-on-fault; `get_invalidate_req()` encodes a fixed legacy invalidation pattern, so register layout changes would be sensitive.
- Study notes: this file is structurally close to other gfxhub versions; the best anchor points are `gart_enable()`, `set_fault_enable_default()`, and `init()`.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/gfxhub_v11_5_0.h`
- Purpose: public declaration header for the GC 11.5.0 GFXHUB function table.
- Important symbols/config: exports `gfxhub_v11_5_0_funcs`.
- Dependencies: relies on shared AMDGPU type definitions.
- Integration role: lets ASIC-specific setup code bind the correct VM hub implementation.
- Risks: minimal; symbol contract only.
- Study notes: use this as the narrow entry point into the larger `.c` implementation.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/gfxhub_v12_0.c`
- Purpose: single-instance GFXHUB implementation for GC 12.0, broadly analogous to v11.5.0 but using GC 12.0 register definitions and fault-status field names.
- Important symbols/config: `gfxhub_client_ids[]`, default `regGCVM_L2_CNTL{3,4,5}_DEFAULT`, `gfxhub_v12_0_vmhub_funcs`, and exported `gfxhub_v12_0_funcs`.
- Dependencies: `amdgpu`, `gfxhub_v12_0.h`, GC 12.0 register headers, `soc24_enum.h`, `soc15_common.h`.
- Integration role: provides VM hub setup, GART enable/disable, invalidate request encoding, fault printing, and `adev->vmhub[AMDGPU_GFXHUB(0)]` offset initialization for GC 12.0 devices.
- Risks: same SR-IOV split as v11.5.0; `setup_vmid_config()` has slightly mixed offset usage (`RREG32_SOC15_OFFSET(..., i)` then writes using `i * hub->ctx_distance`), so this area is worth double-checking in future edits; fault-stop behavior again controls crash vs default-page semantics.
- Study notes: compare side-by-side with v11.5.0 to isolate architectural deltas; most logic is parallel except for register naming and minor addressing details.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/gfxhub_v12_0.h`
- Purpose: public declaration header for the GC 12.0 GFXHUB function table.
- Important symbols/config: exports `gfxhub_v12_0_funcs`.
- Dependencies: shared AMDGPU declarations only.
- Integration role: provides the bind point for ASIC-specific VM hub selection.
- Risks: minimal.
- Study notes: no logic here; all behavior lives in the `.c`.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/gfxhub_v12_1.c`
- Purpose: multi-XCC GFXHUB implementation for GC 12.1, including per-XCC VM hub register programming, GART enable/disable across instance masks, fault policy updates, and XCP suspend/resume hooks.
- Important symbols/config: exported `gfxhub_v12_1_funcs` and `gfxhub_v12_1_xcp_funcs`; helpers are consistently split into `xcc_...` variants taking an `xcc_mask`. Supports `pdb0_bo`-backed VMID0 page tables, 64-bit FB-location registers, and separate LO32/HI32 fault-control registers.
- Dependencies: `amdgpu`, `amdgpu_xcp`, `gfxhub_v12_1.h`, GC 12.1 register headers, `soc_v1_0_enum.h`, `soc15_common.h`, and `for_each_inst`/`NUM_XCC` style helpers.
- Integration role: this is the first gfxhub file in the set that is explicitly partition/XCC aware; it initializes `adev->vmhub[AMDGPU_GFXHUB(i)]` per instance and exposes XCP resume/suspend so partition management can reprogram only selected hubs.
- Risks: more state combinations than older gfxhub files due to XCC masks, SR-IOV, `pdb0_bo`, and XCP resume flows; comments note missing support for full 64-bit fault-status interpretation; many `TODO` notes signal unfinished review areas.
- Study notes: focus on `gfxhub_v12_1_xcc_gart_enable()`, `gfxhub_v12_1_xcc_set_fault_enable_default()`, and `gfxhub_v12_1_xcc_init()` to understand the multi-instance model. This file is the clearest bridge between VM setup and XCP partitioning.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/gfxhub_v12_1.h`
- Purpose: public declaration header for GC 12.1 GFXHUB and XCP hooks.
- Important symbols/config: exports `gfxhub_v12_1_funcs` and `gfxhub_v12_1_xcp_funcs`.
- Dependencies: shared AMDGPU declarations.
- Integration role: makes both normal VM-hub operations and partition-aware callbacks visible to other units.
- Risks: minimal, but any signature drift affects both VM and XCP wiring.
- Study notes: the presence of both exports mirrors the split seen in `gfx_v9_4_3.h`.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/gfxhub_v1_0.c`
- Purpose: older GFXHUB implementation for GC 9.0-era hardware, still handling VM page-table programming, GART/system aperture setup, L1/L2 enablement, VMID configuration, invalidation, and fault policy.
- Important symbols/config: exported `gfxhub_v1_0_funcs`; uses legacy `mm...` register names and default values from `gc_9_0_default.h`. Notable special cases include `pdb0_bo` support, Raven2/Renoir/Green Sardine aperture workaround, Aldebaran no-retry/XNACK handling, and borrowed `gfxhub_v1_1_get_xgmi_info`.
- Dependencies: `amdgpu`, `gfxhub_v1_0.h`, `gfxhub_v1_1.h`, GC 9.0 register/default headers, `vega10_enum.h`, `soc15_common.h`.
- Integration role: baseline VM hub backend for earlier SOC15 GPUs; its exported vtable includes `get_xgmi_info`, unlike the newer files in this set.
- Risks: hardware-specific conditionals are dense and encode multiple generations in one file; SR-IOV handling avoids some GMC writes; `translate_further` changes both page-table depth and block-size math, so address-space assumptions are subtle.
- Study notes: this file is useful as the historical template for later gfxhub versions. The clearest generation-specific branches are in `init_system_aperture_regs()`, `setup_vmid_config()`, and `gart_disable()`.
