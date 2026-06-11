# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/vcn_v4_0_5.c

Source group: `group-001365-fee8b046f161`
Grouped report: `Docs/researches/groups/group-001365-fee8b046f161_research.md`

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
