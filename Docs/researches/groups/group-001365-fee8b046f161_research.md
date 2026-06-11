## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/vcn_v4_0_5.c`
- Purpose: full AMDGPU VCN 4.0.5 backend for lifecycle, firmware/ring setup, power-gating, clock-gating, DPG mode, interrupt handling, and ring reset for the unified encode/decode queue.
- Important symbols/config:
  - `vcn_reg_list_4_0_5`: register dump list used by `amdgpu_vcn_reg_dump_init`.
  - `vcn_v4_0_5_early_init/sw_init/sw_fini/hw_init/hw_fini/suspend/resume`: IP block entrypoints wired through `vcn_v4_0_5_ip_funcs`.
  - `vcn_v4_0_5_mc_resume` and `_mc_resume_dpg_mode`: program VCPU cache/non-cache BARs for firmware, stack, context, and `fw_shared`.
  - `vcn_v4_0_5_start/_stop` and DPG variants: bring VCPU/ring online or quiesce/reset it.
  - `vcn_v4_0_5_unified_ring_vm_funcs`: unified ring ops reuse `vcn_v2_0` emit helpers.
  - `vcn_v4_0_5_process_interrupt`: handles unified queue fence interrupts and poison interrupts.
- Dependencies:
  - Heavy reliance on common AMDGPU VCN helpers such as `amdgpu_vcn_*`, `amdgpu_ring_*`, `amdgpu_irq_add_id`, `amdgpu_dpm_enable_vcn`.
  - Register access is via `SOC15`/`SOC24`-style macros and versioned register headers `vcn_4_0_5_offset.h` / `sh_mask.h`.
  - Uses firmware-shared structs, doorbell indices, and per-instance state from `struct amdgpu_device`.
- Integration role:
  - Registers `vcn_v4_0_5_ip_block` as the VCN IP implementation for rev 4.0.5.
  - Converts the first encode ring into the “unified ring” for scheduling and fence completion.
  - Exposes reset support, sysfs reset mask support, optional SR-IOV MM table allocation, and fwlog hookup.
- Risks:
  - Many flows branch on DPG, SR-IOV, PSP firmware loading, and harvested instances; behavior depends heavily on flags and instance topology.
  - `vcn_v4_0_5_set_unified_ring_funcs` mutates the shared static ring-func table at runtime to set `secure_submission_supported`; that is global state, not per-device/per-instance.
  - Start/stop paths use tight polling and manual reset retries; bring-up failures can be timing-sensitive.
- Study notes:
  - Compare non-DPG vs DPG start paths first; they contain most of the hardware programming differences.
  - The ring is “unified” only logically; it is still stored in `ring_enc[0]`.
  - `set_pg_state` is per-instance, but top-level IP power gating is delegated through generic `vcn_set_powergating_state`.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/vcn_v4_0_5.h`
- Purpose: minimal declaration header for VCN 4.0.5.
- Important symbols/config:
  - `enum amdgpu_vcn_v4_0_5_sub_block` currently exposes only `AMDGPU_VCN_V4_0_5_VCPU_VCODEC`.
  - `extern const struct amdgpu_ip_block_version vcn_v4_0_5_ip_block`.
- Dependencies:
  - Intended for other AMDGPU compilation units that need the IP block registration or sub-block IDs.
- Integration role:
  - Provides the public name for the VCN 4.0.5 IP block object.
- Risks:
  - The sub-block enum is very small; any future RAS/poison expansion would need matching updates elsewhere.
- Study notes:
  - This file is mostly an interface anchor; nearly all behavior lives in the `.c`.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/vcn_v5_0_0.c`
- Purpose: VCN 5.0.0 implementation of firmware/ring setup, DPG/non-DPG start-stop, interrupts, and unified ring operations.
- Important symbols/config:
  - `vcn_reg_list_5_0`, `amdgpu_ih_clientid_vcns`.
  - `vcn_v5_0_0_mc_resume` and `_mc_resume_dpg_mode`: use `struct amdgpu_vcn5_fw_shared`.
  - `vcn_v5_0_0_start/_stop`, `pause_dpg_mode`, unified ring getters/setters/reset.
  - `vcn_v5_0_0_ip_funcs` and `vcn_v5_0_0_ip_block`.
- Dependencies:
  - Same generic AMDGPU VCN/ring/IRQ helpers as 4.0.5.
  - Uses `SOC24_DPG_MODE_OFFSET`/`WREG32_SOC24_DPG_MODE` in DPG paths, unlike the 4.0.5 `SOC15` DPG programming.
  - Reuses `vcn_v2_0` emit helpers for ring packet generation.
- Integration role:
  - Serves as the rev 5.0.0 VCN IP backend and preserves the same “unified ring in `ring_enc[0]`” model.
  - Initializes fw-shared flags for unified queue and SMU DPM interface.
- Risks:
  - `vcn_v5_0_0_disable_clock_gating` and `enable_clock_gating` are empty stubs, so clock-gating state transitions are effectively no-ops in visible code.
  - The DPG path omits some setup seen in 4.0.5, suggesting the hardware contract changed or the implementation is intentionally slimmer.
  - No explicit SR-IOV-specific ring doorbell branching in `sw_init`; doorbell layout is fixed here.
- Study notes:
  - This file reads like a transition generation: same structure as 4.0.5, but with reduced CG programming and `vcn5` fw-shared layout.
  - Useful baseline for spotting what 5.0.1 and 5.0.2 add for multi-AID and RAS.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/vcn_v5_0_0.h`
- Purpose: constant and IP block declarations for VCN 5.0.0.
- Important symbols/config:
  - SOC/IP address constants: `VCN_VID_SOC_ADDRESS`, `VCN_AON_SOC_ADDRESS`, `VCN1_*`, plus `VCN_VID_IP_ADDRESS` and `VCN_AON_IP_ADDRESS`.
  - `extern const struct amdgpu_ip_block_version vcn_v5_0_0_ip_block`.
- Dependencies:
  - Intended as a small shared-definition header for VCN 5.0.0 users.
- Integration role:
  - Publishes address constants and the IP block symbol.
- Risks:
  - This file only declares constants; whether they are used consistently is determined elsewhere.
- Study notes:
  - The address constants are not referenced in the visible `.c` chunk, so they are likely consumed by other files.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/vcn_v5_0_1.c`
- Purpose: VCN 5.0.1 backend with added multi-instance/AID awareness, SR-IOV MMSCH startup, JPEG-aware reset sequencing, and VCN RAS/ACA support.
- Important symbols/config:
  - `vcn_v5_0_1_late_init`: computes `supported_reset`, conditionally enabling per-queue reset based on MP0 IP version, PSP SOS FW version, DPM support, and non-SR-IOV.
  - `vcn_v5_0_1_fw_shared_init`: idempotent fw-shared bring-up helper.
  - `GET_INST(VCN, i)`: central to physical-instance/AID mapping throughout hw access.
  - `vcn_v5_0_1_start_sriov`: builds an `mmsch_v5_0` init table and submits it through VF mailbox registers.
  - `vcn_v5_0_1_ring_reset`: coordinates VCN reset with JPEG schedulers/power gating and uses `amdgpu_dpm_reset_vcn`.
  - RAS pieces: poison IRQ setup, `vcn_v5_0_1_query_poison_status`, ACA bank parsing/validation, and `vcn_v5_0_1_set_ras_funcs`.
- Dependencies:
  - Pulls in `vcn_v4_0_3` ring emit helpers for VM flush/HDP flush/wreg/wait.
  - Depends on `mmsch_v5_0.h`, RAS helpers, ACA helpers, node-id mapping, JPEG block state, and generic VCN helpers.
  - Uses `SOC24_DPG_MODE` for SRAM programming in DPG mode and `SOC15` direct register programming otherwise.
- Integration role:
  - Upgrades the VCN backend for hardware where VCN instances are mapped through AIDs rather than simple linear register instances.
  - Adds VF-specific startup through MMSCH rather than guest-owned PG/CG.
  - Integrates VCN poison reporting into the broader AMDGPU RAS framework.
- Risks:
  - `vcn_v5_0_1_set_irq_funcs` increments `adev->vcn.inst->irq.num_types` in a loop but only touches the first instance pointer explicitly; this is a visible oddity worth checking in surrounding data layout.
  - `sw_init` registers unified trap and poison IRQs only against `adev->vcn.inst->irq` / `ras_poison_irq`, not per-instance arrays as in earlier generations.
  - Clock-gating functions are empty stubs here too.
  - Several paths assume DPG and reset interactions with JPEG; failures can cascade across IP blocks.
- Study notes:
  - This file is best read in layers: common VCN logic, then AID remapping, then SR-IOV MMSCH path, then RAS/reset additions.
  - `node_id_to_phys_map`-based interrupt routing is the main architectural shift from earlier client-id-based instance selection.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/vcn_v5_0_1.h`
- Purpose: small header for VCN 5.0.1 register and RAS sub-block definitions.
- Important symbols/config:
  - `regVCN_RRMT_CNTL` and base index.
  - `enum amdgpu_vcn_v5_0_1_sub_block` with `AMDGPU_VCN_V5_0_1_VCPU_VCODEC`.
  - `extern const struct amdgpu_ip_block_version vcn_v5_0_1_ip_block`.
- Dependencies:
  - Used by the `.c` file for RRMT capability probing and poison-subblock enumeration.
- Integration role:
  - Publishes the VCN 5.0.1 IP block and the sub-block ID namespace used by poison querying.
- Risks:
  - Header guard uses mixed case `__VCN_v5_0_1_H__`; harmless if unique, but inconsistent with nearby headers.
- Study notes:
  - Only the RRMT register and poison enum are exposed here; most feature logic is internal to the `.c`.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/vcn_v5_0_2.c`
- Purpose: VCN 5.0.2 backend, structurally close to 5.0.1 but simpler: no visible RAS layer, no ring reset callback, and a leaner SR-IOV/AID-oriented setup.
- Important symbols/config:
  - `vcn_v5_0_2_fw_shared_init`, `sw_init/sw_fini`, `hw_init/hw_fini`.
  - `vcn_v5_0_2_mc_resume` and `_mc_resume_dpg_mode`.
  - `vcn_v5_0_2_start/_stop`, `pause_dpg_mode`, unified ring pointer accessors.
  - `vcn_v5_0_2_unified_ring_vm_funcs`: uses `vcn_v4_0_3` emit helpers but has no `.reset` method.
- Dependencies:
  - Reuses `GET_INST(VCN, i)` and `aid_id` mapping like 5.0.1.
  - Uses `SOC_V1_0_IH_CLIENTID_VCN` instead of `SOC15_IH_CLIENTID_VCN` for unified trap registration.
  - Relies on common VCN helpers plus `vcn_v4_0_3` packet emit helpers.
- Integration role:
  - Provides the rev 5.0.2 VCN IP block and continues the multi-AID unified-ring model.
  - Initializes only the unified trap IRQ, sets reset mask, and exposes sysfs reset mask support.
- Risks:
  - `sw_fini` does a raw `kfree(adev->vcn.ip_dump); //TODO check`, which is visibly unfinished.
  - Clock-gating functions are empty.
  - `hw_init` reads `regVCN_RRMT_CNTL` bit `0x200`, while 5.0.1 checked bit `0x100`; visible hardware-semantic divergence needs external confirmation.
  - Start polling delays are much longer than earlier versions (`mdelay(1000)`), making failure handling slower and more timing-sensitive.
- Study notes:
  - This is a trimmed variant of 5.0.1; compare it against 5.0.1 to see which enterprise/SR-IOV/RAS pieces were removed.
  - Lack of a ring reset callback means recovery likely depends on higher-level reset paths.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/vcn_v5_0_2.h`
- Purpose: declaration-only header for VCN 5.0.2.
- Important symbols/config:
  - `extern const struct amdgpu_ip_block_version vcn_v5_0_2_ip_block`.
- Dependencies:
  - Included by code that needs the rev 5.0.2 IP block descriptor.
- Integration role:
  - Exposes the single public symbol for this revision.
- Risks:
  - Header is intentionally minimal; no revision-specific constants are exposed here.
- Study notes:
  - Nearly all version-specific detail lives in the `.c`.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/vega10_ih.c`
- Purpose: interrupt handler (IH) ring controller implementation for Vega10-class hardware, covering ring register offsets, ring enable/disable, doorbells, overflow handling, self-IRQ dispatch, and IP block registration.
- Important symbols/config:
  - `vega10_ih_init_register_offset`: fills `struct amdgpu_ih_regs` for ring0/1/2 using `SOC15_REG_OFFSET`.
  - `vega10_ih_toggle_ring_interrupts` and `_toggle_interrupts`: enable/disable RBs, with PSP programming in SR-IOV.
  - `vega10_ih_rb_cntl` and `vega10_ih_doorbell_rptr`: compose hardware register fields for ring setup.
  - `vega10_ih_enable_ring`, `vega10_ih_irq_init`, `vega10_ih_irq_disable`.
  - `vega10_ih_get_wptr` / `set_rptr`: core producer/consumer pointer maintenance and overflow recovery.
  - `vega10_ih_self_irq`: schedules work for ring1/ring2 when ring0 reports a WPTR update IV.
- Dependencies:
  - Uses generic AMDGPU IH infrastructure (`amdgpu_ih_ring_init`, `amdgpu_irq_init`, decode helpers).
  - Depends on `OSSSYS` register headers and `soc15_common.h`.
  - Integrates with NBIO doorbell configuration and PSP register programming for VFs.
- Integration role:
  - Registers `vega10_ih_ip_block` and binds `adev->irq.ih_funcs`.
  - Allocates three hardware IH rings plus the software ring, configures doorbells, and exposes clock-gating control.
- Risks:
  - `is_idle`, `wait_for_idle`, and `soft_reset` are TODO-style stubs, so IP-framework hooks are incomplete.
  - Overflow recovery advances `rptr` by 32 entries heuristically; it is defensive, not lossless.
  - Only ring0 supports writeback memory; other rings fall back to register reads.
- Study notes:
  - The main state lives in `adev->irq.{ih,ih1,ih2,ih_soft}` plus per-ring `ih_regs`.
  - SR-IOV support is mixed in at register-programming points rather than abstracted into a separate backend.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/vega10_ih.h`
- Purpose: public declarations for Vega10 IH IP objects.
- Important symbols/config:
  - `extern const struct amd_ip_funcs vega10_ih_ip_funcs`.
  - `extern const struct amdgpu_ip_block_version vega10_ih_ip_block`.
- Dependencies:
  - Imported by code that instantiates or references the Vega10 IH block.
- Integration role:
  - Simple interface header for the IH implementation.
- Risks:
  - No private constants or helpers here; this is purely linkage-facing.
- Study notes:
  - Useful only as the symbol declaration companion to `vega10_ih.c`.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/vega10_reg_init.c`
- Purpose: initializes per-HWIP register base tables and default doorbell index layout for Vega10-era devices.
- Important symbols/config:
  - `vega10_reg_base_init`: fills `adev->reg_offset[HWIP][instance]` for many IP blocks from generated `*_BASE.instance[i]` tables.
  - `vega10_doorbell_index_init`: assigns all major doorbell slots, including MEC, GFX, SDMA, IH, UVD/VCE, VCN, and range metadata.
- Dependencies:
  - Requires generated base tables from `vega10_ip_offset.h` and common AMDGPU device structures.
- Integration role:
  - Foundational early setup used by many later register macros and doorbell users, including VCN and IH code in this work item.
- Risks:
  - The loop comment notes only a subset of HW blocks are initialized, so missing mappings would fail later register access.
  - Doorbell indices are hard-coded symbolic assignments; any mismatch with firmware/hardware expectations would affect multiple engines.
- Study notes:
  - This file explains where `adev->doorbell_index.vcn.*` and `adev->doorbell_index.ih` come from in the other files.
  - It also shows `VCN_HWIP` exists alongside legacy `UVD_HWIP`/`VCE_HWIP`, reflecting mixed-generation multimedia support.
