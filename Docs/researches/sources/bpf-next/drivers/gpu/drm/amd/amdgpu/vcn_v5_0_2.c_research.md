# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/vcn_v5_0_2.c

Source group: `group-001365-fee8b046f161`
Grouped report: `Docs/researches/groups/group-001365-fee8b046f161_research.md`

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
