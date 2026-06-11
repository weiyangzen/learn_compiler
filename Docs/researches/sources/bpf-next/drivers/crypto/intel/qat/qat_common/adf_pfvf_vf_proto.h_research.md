# Research: sources/bpf-next/drivers/crypto/intel/qat/qat_common/adf_pfvf_vf_proto.h

Source group: `group-001242-76b45e148387`
Grouped report: `Docs/researches/groups/group-001242-76b45e148387_research.md`

## `sources/bpf-next/drivers/crypto/intel/qat/qat_common/adf_pfvf_vf_proto.h`
Purpose/role: VF protocol public entry points for send/request/block-request and communication enablement. Important symbols: `adf_send_vf2pf_msg()`, `adf_send_vf2pf_req()`, `adf_send_vf2pf_blkmsg_req()`, `adf_enable_vf2pf_comms()`.
Dependencies/integration: used by VF higher-level messaging code. Risks/study notes: no logic here; it marks the transport/protocol boundary on the VF side.
