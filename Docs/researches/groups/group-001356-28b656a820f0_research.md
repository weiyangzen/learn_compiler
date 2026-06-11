## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/sdma_v3_0.c`
- Purpose: SDMA v3.x IP block for VI-era ASICs (Tonga/Fiji/Polaris/Carrizo/Stoney). It owns firmware loading, ring bring-up, VM PTE programming, buffer copy/fill helpers, IRQ handling, clock-gating, and soft-reset plumbing for SDMA0/1.
- Important symbols/config: `sdma_offsets[]` maps logical instance to MMIO offset; large `golden_settings_*` and `*_mgcg_cgcg_init[]` tables encode per-ASIC register programming; `MODULE_FIRMWARE(...)` ties chip names to `*_sdma.bin` assets; `sdma_v3_0_ip_block` and `sdma_v3_1_ip_block` export the IP descriptors.
- Ring model: one gfx ring per SDMA instance, 32-bit wptr/rptr handling, optional doorbell or pollmem mode, 8-DW IB alignment, optional “burst NOP” enabled when firmware `feature_version >= 20`. `sdma_v3_0_ring_funcs` wires fence, VM flush, HDP flush, IB submission, tests, and register write packets into the generic amdgpu scheduler.
- VM/buffer integration: `sdma_v3_0_vm_*` functions emit SDMA packets for copying/writing/generated PTE/PDEs; `sdma_v3_0_buffer_funcs` registers linear copy/fill as the MM manager’s move/fill backend, with a hardware-limited max transfer size of `0x3fffe0`.
- Lifecycle/integration role: `early_init` selects instance count, loads microcode, and installs ring/VM/IRQ ops; `sw_init` registers trap and illegal-instruction IRQs and creates rings; `hw_init` applies golden registers and starts engines; `hw_fini/suspend/resume` toggle context switch and engine halt state; idle/soft-reset hooks integrate with the common IP block framework.
- Dependencies: heavy use of amdgpu core helpers (`amdgpu_ucode_request`, `amdgpu_ring_init`, `amdgpu_ib_schedule`, `amdgpu_irq_add_id`, `amdgpu_gmc_emit_flush_gpu_tlb`), plus VI register headers and SDMA packet macros from `tonga_sdma_pkt_open.h`.
- Risks: compute/RLC paths are mostly placeholders (`sdma_v3_0_rlc_stop`, `sdma_v3_0_rlc_resume` are TODOs), several BE comments indicate unverified endian handling, unsupported ASICs hit `BUG()`, and microcode file naming is string-coupled to `asic_type`.
- Study notes: compare v3 packet length conventions with v4; note that VM flush explicitly polls invalidate completion here, unlike newer versions; observe how SRBM-based soft reset only restarts gfx rings, not compute queues.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/sdma_v3_0.h`
- Purpose: tiny declaration header for the v3 SDMA IP blocks.
- Important symbols: exports `sdma_v3_0_ip_block` and `sdma_v3_1_ip_block` as `struct amdgpu_ip_block_version`.
- Integration role: lets ASIC-specific setup code reference the v3 SDMA implementation without pulling in the `.c` file directly.
- Study note: no private structs or helpers are exposed; this header is purely an external registration surface.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/sdma_v4_0.c`
- Purpose: SDMA v4.x implementation for SOC15-era GPUs/APUs (Vega, Raven/Picasso/Renoir, Arcturus, Aldebaran). It extends v3 with 64-bit ring pointers, optional page queues, broader IRQ coverage, RAS support, IP-state dumping, and more IP-version-specific bring-up logic.
- Important symbols/config: `sdma_reg_list_4_0[]` defines registers captured for IP dumps; `golden_settings_*` tables are keyed by exact `IP_VERSION`; `WREG32_SDMA/RREG32_SDMA` route instance-relative MMIO; `sdma_v4_0_ip_funcs` and `sdma_v4_0_ip_block` publish the implementation.
- Ring model: separate gfx and optional page rings per instance, 64-bit doorbell-backed wptr/rptr, alignment mask `0xff`, and page-ring-specific funcs in `sdma_v4_0_page_ring_funcs`. `sdma_v4_0_fw_support_paging_queue()` gates page-queue exposure by firmware version and IP version.
- Firmware/load path: `sdma_v4_0_init_microcode()` uses shared firmware memory for Arcturus/Aldebaran but per-instance firmware otherwise; `sdma_v4_0_start()` skips manual load when firmware comes through PSP, and toggles halt/context-switch differently for SR-IOV VFs.
- IRQ/RAS/debug integration: trap/ECC/VM-hole/doorbell-invalid/poll-timeout/SRBM-write IRQs are registered per instance; `sdma_v4_0_set_ras_funcs()` chooses between built-in v4.0 RAS and external `sdma_v4_4_ras`; IP dump support snapshots `sdma_reg_list_4_0[]` into `adev->sdma.ip_dump`.
- Power/clock features: `sdma_v4_0_setup_ulv()` tweaks ULV only for specific device IDs; `sdma_v4_1_*power_gating` handles SDMA 4.1 PG; medium-grain clock gating and light sleep are driver-controlled via `cg_flags`.
- Dependencies: SOC15 register abstractions, NBIO HDP flush callbacks, PSP firmware loading policy, amdgpu RAS helpers, and packet macros from `vega10_sdma_pkt_open.h`.
- Risks: `sdma_v4_0_rlc_stop()` and `sdma_v4_0_soft_reset()` are TODOs; page queue is explicitly disabled for some SR-IOV cases; light-sleep update loops over instances but reads/writes instance `0` only, so per-instance intent is not reflected in the code; ring-id meanings for trap IRQs vary by IP version and need careful tracing.
- Study notes: packet count semantics changed from v3 (`byte_count - 1`, `ndw - 1`, `count - 1`); newer VM flush relies on `amdgpu_gmc_emit_flush_gpu_tlb()` without the extra explicit poll used in v3.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/sdma_v4_0.h`
- Purpose: public declaration header for SDMA v4.0 implementation objects.
- Important symbols: exports `sdma_v4_0_ip_funcs` and `sdma_v4_0_ip_block`.
- Integration role: consumers can bind directly to the IP-function table or to the versioned IP block descriptor.
- Study note: unlike the v3 header, this one exposes both the raw `amd_ip_funcs` table and the wrapped `amdgpu_ip_block_version`.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/sdma_v4_4.c`
- Purpose: helper module for SDMA v4.4-specific RAS accounting, used by `sdma_v4_0.c` when IP version is `4.4.0`.
- Important symbols/config: hardcoded per-instance register deltas (`SDMA1_REG_OFFSET` … `SDMA4_REG_OFFSET`), `sdma_v4_4_get_reg_offset()`, `sdma_v4_4_ras_fields[]`, and exported `sdma_v4_4_ras` / `sdma_v4_4_ras_hw_ops`.
- Integration role: supplies query/reset callbacks for SDMA EDC counters across five instances, splitting error extraction across `regSDMA0_EDC_COUNTER` and `regSDMA0_EDC_COUNTER2`, then attaching through `adev->sdma.ras`.
- Error model: all detected SED fields are accumulated into `ue_count`, while `ce_count` is forced to zero; reset clears counters by writing zero to both EDC registers for each instance.
- Dependencies: relies on SOC15 RAS field macros, core RAS enable checks, and the surrounding SDMA v4.0 code to select and invoke this backend.
- Risks: register layout is encoded with fixed offsets instead of table-driven discovery; field-to-register mapping must stay aligned with autogenerated headers; `SDMA_MC_RDRET_BUF_SED` reuses the `SDMA_MC_WR_ADDR_FIFO_SED` field macro, which is worth verifying against hardware docs.
- Study notes: this file is not a standalone IP block implementation; it only fills the gap where SDMA 4.4 error counters differ from earlier v4.x handling.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/sdma_v4_4.h`
- Purpose: declaration header for the SDMA v4.4 RAS helper object.
- Important symbols: exports mutable `sdma_v4_4_ras` as `struct amdgpu_sdma_ras`.
- Integration role: included by `sdma_v4_0.c` so it can assign the v4.4-specific RAS backend during early init.
- Study note: no IP block descriptor is declared here because the main execution path still lives in `sdma_v4_0.c`.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/sdma_v4_4_2.c`
- Purpose: SDMA v4.4.2+ implementation for newer multi-instance/MCM GPUs. It largely follows v4.0 structure but adds per-AID instance mapping, queue-level reset/restore, XCP suspend/resume hooks, newer RAS/ACA handling, and reset-mask policy.
- Important symbols/config: `sdma_reg_list_4_4_2[]` drives IP dumps; `sdma_v4_4_2_get_reg_offset()` uses `GET_INST(SDMA0, instance)` for physical-instance routing; `MODULE_FIRMWARE("amdgpu/sdma_4_4_2.bin" ... )` lists shared firmware names; `sdma_v4_4_2_ip_block` and `sdma_v4_4_2_xcp_funcs` export block and partition hooks.
- Ring/reset model: gfx and page ring funcs support 64-bit pointers and queue reset via `.reset = sdma_v4_4_2_reset_queue`; queue stop caches `cached_rptr` and marks `gfx_guilty/page_guilty` based on `*_CONTEXT_STATUS.SELECTED`; restore replays cached pointers so non-guilty queues continue, while guilty queues skip bad commands by advancing RPTR to WPTR.
- Firmware/lifecycle: early init loads firmware context, installs ring/buffer/VM/IRQ/RAS ops, and currently leaves page queues disabled because `sdma_v4_4_2_fw_support_paging_queue()` always returns false; late init updates supported reset types only after SMU capability setup; hw init/hw fini/start paths work on instance masks with `for_each_inst`.
- IRQ/integration: trap/ECC/VM-hole/doorbell-invalid/poll-timeout/SRBM-write/context-empty IRQs are registered per instance-in-AID; trap routing must combine `client_id` with `entry->node_id` and stored `aid_id` to find the real logical SDMA instance; XCP hooks allow suspend/resume of an instance mask instead of the whole block.
- RAS handling: `sdma_v4_4_2_ras` uses generic instance-aware RAS register lists for uncorrectable error status, per-memory-block naming, reset/query helpers, and ACA binding through `sdma_v4_4_2_ras_late_init`; CE handling comes from ACA bank parsing rather than the older EDC-counter approach.
- Dependencies: broader than older versions, including `amdgpu_xcp.h`, `amdgpu_reset.h`, DPM reset hooks, SMUIO socket/die info, ACA interfaces, and KFD suspend/resume during queue reset.
- Risks: several core areas are still stubs (`sdma_v4_4_2_inst_rlc_stop`, `sdma_v4_4_2_init_pg`, `sdma_v4_4_2_soft_reset`); page queues are effectively disabled by policy; per-queue reset depends on exact GC IP version, MEC firmware, DPM support, and debug flags; interrupt-to-instance resolution is more complex and easy to mis-handle on multi-AID systems.
- Study notes: this file is the clearest place to study amdgpu’s queue-level recovery story; contrast its mask-based helpers with the simpler all-instance loops in v4.0, and note that SR-IOV remaps some client IDs in `sdma_v4_4_2_irq_id_to_seq()`.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/sdma_v4_4_2.h`
- Purpose: public declaration header for the SDMA v4.4.2 implementation and its XCP hooks.
- Important symbols: exports `sdma_v4_4_2_ip_funcs`, `sdma_v4_4_2_ip_block`, and `sdma_v4_4_2_xcp_funcs`.
- Integration role: allows the core driver to register the SDMA block normally and to attach partition-aware suspend/resume callbacks where XCP is used.
- Study note: this is the only header in the set that exposes both IP block metadata and a secondary control surface (`amdgpu_xcp_ip_funcs`).
