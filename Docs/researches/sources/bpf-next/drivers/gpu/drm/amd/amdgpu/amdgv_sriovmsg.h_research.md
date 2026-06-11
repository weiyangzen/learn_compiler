# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgv_sriovmsg.h

Source group: `group-001333-1ecd298d0a0d`
Grouped report: `Docs/researches/groups/group-001333-1ecd298d0a0d_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgv_sriovmsg.h`
- Defines the SR-IOV shared-memory ABI between PF and VF: layout versions, offsets/sizes, PF2VF and VF2PF message payloads, mailbox opcodes, RAS telemetry payloads, and init-data headers.
- Important ABI objects are `struct amd_sriov_msg_init_data_header`, `struct amd_sriov_msg_pf2vf_info`, `struct amd_sriov_msg_vf2pf_info`, the feature/capability unions, mailbox request/response enums, and `struct amdsriov_ras_telemetry`. The file uses `#pragma pack(push, 1)` and `_Static_assert` to guarantee exact 1 KB mailbox sizing and telemetry bounds.
- Integration role: wire-format contract for virtualization firmware/driver communication. Risks/study notes: this is highly ABI-sensitive code, especially the packed bitfields/unions and reserved-array sizing; any field reorder/resize is protocol-breaking.
