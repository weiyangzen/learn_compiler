# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/vcn_v4_0_3.c

Source group: `group-001364-70d5352197e9`
Grouped report: `Docs/researches/groups/group-001364-70d5352197e9_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/vcn_v4_0_3.c`
- Purpose: VCN 4.0.3 backend for newer multi-instance/AID hardware, with unified rings, per-instance doorbells via `GET_INST(VCN, i)`, RRMT-aware register normalization, SR-IOV MMSCH boot, DPG start/stop, coordinated JPEG+VCN reset, and expanded RAS/ACA handling.
- Important symbols/configuration: `NORMALIZE_VCN_REG_OFFSET` and `vcn_v4_0_3_normalizn_reqd()` gate ring packet register normalization when RRMT is not enabled; `vcn_v4_0_3_late_init()` gates per-queue reset on DPM support, PSP SOS version, and non-SR-IOV mode; `vcn_v4_0_3_ring_reset()` is notable because it resets VCN through DPM and explicitly coordinates JPEG schedulers/power; `vcn_v4_0_3_unified_ring_vm_funcs` overrides VM flush, register write/wait, HDP flush, and reset behaviors.
- Dependencies: AMDGPU VCN/JPEG/DPM/RAS/ACA infrastructure, `mmsch_v4_0_3`, SOC15 macros, node/AID mapping (`node_id_to_phys_map`), and firmware-shared VCN4 structures. This file interacts with more subsystems than v4.0 because reset now spans JPEG and ACA/RAS logging.
- Integration role: exported via `vcn_v4_0_3_ip_block`; provides the IP lifecycle, shared IRQ source wiring, RAS late-init binding, and unified ring operations for hardware where register addressing and reset flow differ from plain v4.0.
- Risks: `vcn_v4_0_3_stop()` also returns `0` unconditionally, dropping accumulated errors. `vcn_v4_0_3_reset_jpeg_pre_helper()` looks suspicious: it skips waiting when `last_seq` is nonzero and waits when it is zero, which is the opposite of the surrounding comment’s intent. Interrupt routing finds the first instance whose `aid_id` matches `node_id_to_phys_map[entry->node_id]`; with multiple logical instances per AID, that mapping is visibly coarse. IRQ setup is also centralized on `adev->vcn.inst->irq`, so understanding shared-source assumptions is important.
- Study notes: read this file as “v4.0 plus topology awareness.” The key differences are `GET_INST` indirection everywhere, AID/node-based interrupt selection, RRMT-sensitive ring packet emission, and reset coupling with JPEG/RAS.
