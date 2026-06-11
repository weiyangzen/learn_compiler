# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/vcn_v5_0_1.c

Source group: `group-001365-fee8b046f161`
Grouped report: `Docs/researches/groups/group-001365-fee8b046f161_research.md`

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
