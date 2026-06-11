# Research: sources/bpf-next/drivers/crypto/intel/qat/qat_dh895xccvf/adf_dh895xccvf_hw_data.c

Source group: `group-001244-29fa1612e573`
Grouped report: `Docs/researches/groups/group-001244-29fa1612e573_research.md`

## `sources/bpf-next/drivers/crypto/intel/qat/qat_dh895xccvf/adf_dh895xccvf_hw_data.c`
- Purpose: populates `struct adf_hw_device_data` for the DH895xCC virtual function.
- Important symbols: fixed one-accelerator/one-engine mask getters, VF-specific BAR/ring layout, no-op PF-only ops, and `send_admin_init`/`disable_iov` wired to VF2PF notification helpers.
- Dependencies: ADF Gen2 VF PF/VF helpers and CSR/DC init helpers.
- Integration role: VF counterpart to PF hardware-data setup, advertising a reduced capability and delegating management to the PF.
- Risks: many operations are deliberately no-ops, so any caller assuming PF-like functionality on a VF would be wrong.
- Study notes: `adf_devmgr_update_class_index()` is called on both init and cleanup, so class indexing matters for VF enumeration.
