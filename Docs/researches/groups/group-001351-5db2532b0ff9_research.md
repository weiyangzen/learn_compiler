## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/mes_v12_1.c`
- Purpose: GC 12.1 MES IP block implementation. It wires firmware loading, ring/MQD/EOP setup, queue add/remove/reset/map APIs, KIQ handoff, coop-mode setup across XCCs, and a built-in self-test path.
- Important symbols/config: `mes_v12_1_submit_pkt_and_poll_completion()` is the core command path; `mes_v12_1_funcs` exposes MES queue ops; `mes_v12_1_ip_block`/`mes_v12_1_ip_funcs` register the IP lifecycle; `MODULE_FIRMWARE()` names the required MES blobs; `MES_EOP_SIZE`, doorbell programming, and `MES_PIPE_INST()` indexing shape buffer/register layout.
- Dependencies/integration: tightly coupled to `amdgpu_mes`, `amdgpu_ring`, BO/VM/fence helpers, SOC15 register macros, GC 12.1 register headers, MES API packet unions from `mes_v12_api_def.h`, and packet encoders from GFX/SDMA headers. `sw_init()` installs callbacks into `adev->mes`; `hw_init()` initializes each XCC; unified-MES vs legacy-KIQ paths are selected from device flags.
- Risks/study notes: several hard failure paths use `BUG()` for unsupported non-doorbell queues; `mes_v12_1_hw_fini()` is a stub, so teardown is split across other paths; `mes_v12_1_add_hw_queue()` duplicates the `is_aql_queue/gds_size` assignment; `mes_v12_1_reset_hw_queue()` uses `offsetof(union MESAPI__REMOVE_QUEUE, api_status)` for a reset packet; `suspend_gang()`/`resume_gang()` are unimplemented; `mes_v12_1_map_test_bo()` always returns `0` after the error label, which can hide VM update failures; `mes_v12_1_queue_init_register()` computes `data` for `CP_MQD_CONTROL` but writes literal `0`.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/mes_v12_1.h`
- Purpose: minimal public declaration for the MES v12.1 IP block descriptor.
- Integration/risk: exports only `mes_v12_1_ip_block`; no local policy lives here, so compatibility depends entirely on the C implementation and shared `amdgpu_ip_block_version` ABI.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/mmhub_v1_0.c`
- Purpose: MMHUB v1.0 VM/GART bring-up for older SOC15 parts. It programs page-table base/start/end, system/AGP apertures, L1/L2 VM state, VMID contexts, invalidation engines, clock/power gating, and MMHUB RAS counter collection.
- Important symbols/config: `mmhub_v1_0_funcs` is the integration surface; `mmhub_v1_0_init()` seeds `adev->vmhub[]` register offsets/distances; `mmhub_v1_0_gart_enable()` is the ordered bring-up sequence; `mmhub_v1_0_init_saw()` conditionally enables SAW context0; `mmhub_v1_0_ras` plus the large `mmhub_v1_0_ras_fields[]` table decode SEC/DED counts.
- Dependencies/integration: uses SOC15 MMHUB register headers/defaults, `adev->gmc`, `adev->vm_manager`, SR-IOV checks, APU-family quirks, DPM power-gating hooks, and generic RAS helpers. It provides the per-generation `amdgpu_mmhub_funcs` expected by generic VM code.
- Risks/study notes: logic is highly order-sensitive and ASIC-quirk-heavy; SR-IOV skips portions of programming; Raven2/Renoir/Green Sardine aperture workaround is embedded here; RAS decoding is table-driven and easy to break with bad register-field mappings.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/mmhub_v1_0.h`
- Purpose: declares `mmhub_v1_0_funcs` and `mmhub_v1_0_ras`.
- Integration/risk: header is purely linkage surface; consumers rely on the exact struct layouts from common AMDGPU headers.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/mmhub_v1_7.c`
- Purpose: MMHUB v1.7 implementation with expanded VM/GART handling, `pdb0_bo` support, SDMA snoop override programming, clock gating, and richer MMHUB RAS/error-status handling.
- Important symbols/config: `mmhub_v1_7_gart_enable()` sequences aperture/TLB/cache/snoop setup; `mmhub_v1_7_setup_vmid_config()` enables retry faults for VMIDs; `mmhub_v1_7_query_ras_error_count()` and `mmhub_v1_7_query_ras_error_status()` cover both EDC counters and EA error-status registers; `mmhub_v1_7_funcs`/`mmhub_v1_7_ras` are the exported integration objects.
- Dependencies/integration: depends on MMHUB 1.7 register headers, `adev->gmc.pdb0_bo`, XGMI CPU connectivity for `VM_L2_CNTL4`, generic RAS helpers, and common VM hub state in `adev->vmhub`.
- Risks/study notes: the RAS metadata tables are large and hand-maintained; visible copy/paste hazards exist in the table definitions (for example, some `MMEA2` entries reference `MMEA0_*` field macros), so this file deserves careful validation when touched; many paths hardcode context count/ranges and assume stable register layouts.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/mmhub_v1_7.h`
- Purpose: declares the v1.7 MMHUB function table and RAS block.
- Integration/risk: no behavior here; the file exists to bind this generation into the common MMHUB selection logic.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/mmhub_v1_8.c`
- Purpose: MMHUB v1.8 for multi-instance/AID-based devices. It programs VM state across all MMHUB instances, handles SR-IOV PSP-mediated L1-TLB writes, and implements per-instance RAS plus ACA binding.
- Important symbols/config: `for_each_inst(i, adev->aid_mask)` drives most hardware programming; `mmhub_v1_8_funcs` exports the VM/GART hooks; `mmhub_v1_8_ras` adds `ras_late_init`; `mmhub_v1_8_ce_reg_list`/`ue_reg_list` and `mmhub_v1_8_ras_memory_list` feed generic per-instance RAS helpers; ACA parsing is handled by `mmhub_v1_8_aca_bank_ops`.
- Dependencies/integration: depends on `amdgpu_psp` for indirect register programming, `amdgpu_ras_*`/ACA helpers, SMUIO socket/die identification, `aid_mask` instance enumeration, and MMHUB 1.8 register headers.
- Risks/study notes: `set_clockgating()`/`get_clockgating()` are stubs, so clock-gating state is effectively unreported here; per-instance loops make `aid_mask` correctness critical; SR-IOV and `pdb0_bo` branches materially change what is programmed; RAS late-init has another lifecycle dependency via ACA registration.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/mmhub_v1_8.h`
- Purpose: declares `mmhub_v1_8_funcs` and `mmhub_v1_8_ras`.
- Integration/risk: thin generation-selection header only; real complexity is all in the implementation and shared RAS infrastructure.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/mmhub_v2_0.c`
- Purpose: MMHUB v2.0 family support for Navi1x/Sienna Cichlid/Beige Goby. It sets up VM/GART, exposes MMU invalidate/fault-decoding helpers, maps UTCL2 client IDs for fault logs, and manages version-specific clock gating.
- Important symbols/config: `mmhub_v2_0_vmhub_funcs` provides `get_invalidate_req()` and human-readable fault printing; `mmhub_v2_0_init_client_info()` selects sparse client-ID tables by MMHUB IP version; `mmhub_v2_0_setup_vmid_config()` stores `hub->vm_cntx_cntl`; several register writes use `_RLC` variants, reflecting firmware-mediated access.
- Dependencies/integration: tied to MMHUB 2.0 and GC 10.1 register headers, `amdgpu_mmhub_init_client_info()`, IP-version probing, SOC15 common helpers, and generic VM hub code consuming `hub->vmhub_funcs`.
- Risks/study notes: mixed direct vs `_RLC` register access makes privilege/path assumptions important; client tables are sparse, so unmapped CIDs will log as unknown; this file exports no RAS hooks and no `get_fb_location()` callback, so that behavior must come from other generation plumbing.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/mmhub_v2_0.h`
- Purpose: declares `mmhub_v2_0_funcs`.
- Integration/risk: simple linkage header; no RAS or extra helper exports for this generation.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/mmhub_v2_3.c`
- Purpose: MMHUB v2.3 support, apparently for Van Gogh-class hardware. It provides VM/GART programming, UTCL2 fault decode helpers, client-ID mapping, and clock-gating/light-sleep control through CGTT registers.
- Important symbols/config: `mmhub_v2_3_vmhub_funcs` adds invalidate-request generation and fault printing; `mmhub_client_ids_vangogh` is the CID decode table; `mmhub_v2_3_update_medium_grain_clock_gating()` and `_light_sleep()` manipulate ATC/DAGB CGTT state instead of older misc CG bits.
- Dependencies/integration: depends on MMHUB 2.3 register headers, `amdgpu_mmhub_init_client_info()`, common VM hub state, and SR-IOV checks in `gart_enable()`.
- Risks/study notes: no RAS handling in this file; the client-ID table is still sparse; several ranges are hardcoded (`0..14` contexts, `18` invalidation engines), so portability within the generation depends on matching register-model assumptions.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/mmhub_v2_3.h`
- Purpose: declares `mmhub_v2_3_funcs`.
- Integration/risk: header is only a generation switch point for callers selecting the right MMHUB backend.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/mmhub_v3_0.c`
- Purpose: MMHUB v3.0 backend with VM/GART setup, fault decode helpers, client-ID mapping, framebuffer-base helpers, and simplified clock-gating control.
- Important symbols/config: `mmhub_v3_0_funcs` adds `get_fb_location()` and `get_mc_fb_offset()`; `mmhub_v3_0_vmhub_funcs` supplies invalidate-request generation and fault printing; `mmhub_v3_0_init()` seeds extra hub offsets like `vm_l2_bank_select_reserved_cid2` and `vm_contexts_disable`; client decode uses `mmhub_client_ids_v3_0_0`.
- Dependencies/integration: depends on MMHUB 3.0 register headers, generic `amdgpu_mmhub_init_client_info()`, SR-IOV checks, and the common `adev->vmhub`/`adev->mmhub` structures.
- Risks/study notes: `setup_vmid_config()` uses global `amdgpu_noretry` instead of per-device `adev->gmc.noretry`, unlike several earlier generations; clock-gating support only toggles ATC L2 bits while older DAGB logic is compiled out with `#if 0`, so reported gating coverage is partial by design; there is no RAS implementation in this file.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/mmhub_v3_0.h`
- Purpose: declares `mmhub_v3_0_funcs`.
- Integration/risk: minimal interface header; all generation-specific semantics live in the implementation and common MMHUB structs.
