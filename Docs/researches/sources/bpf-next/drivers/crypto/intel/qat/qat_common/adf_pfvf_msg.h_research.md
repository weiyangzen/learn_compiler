# Research: sources/bpf-next/drivers/crypto/intel/qat/qat_common/adf_pfvf_msg.h

Source group: `group-001242-76b45e148387`
Grouped report: `Docs/researches/groups/group-001242-76b45e148387_research.md`

## `sources/bpf-next/drivers/crypto/intel/qat/qat_common/adf_pfvf_msg.h`
Purpose/role: protocol definition for PF<->VF messaging across Gen2 and Gen4 layouts, including message types, compatibility versions, bit masks, and block-message payload structs. Important symbols: `struct pfvf_message`, `enum pf2vf_msgtype`, `enum vf2pf_msgtype`, compatibility enums, block request/response masks, and packed structs `capabilities_v[1-3]` and `ring_to_svc_map_v1`.
Dependencies/integration: used by both PF and VF protocol implementations plus CSR encoding helpers. Risks/study notes: this is the wire-format contract; generation-specific limits matter because Gen2 only has 4 message-type bits while Gen4 extends values from `0x10`.
