# Research: sources/bpf-next/drivers/crypto/intel/qat/qat_common/adf_pfvf_pf_proto.c

Source group: `group-001242-76b45e148387`
Grouped report: `Docs/researches/groups/group-001242-76b45e148387_research.md`

## `sources/bpf-next/drivers/crypto/intel/qat/qat_common/adf_pfvf_pf_proto.c`
Purpose/role: PF-side protocol engine for receiving VF messages, answering version/block/reset requests, and updating VF state. Important symbols: `adf_send_pf2vf_msg()`, `adf_recv_vf2pf_msg()`, `handle_blkmsg_req()`, `handle_rp_reset_req()`, `adf_handle_vf2pf_msg()`, `adf_recv_and_handle_vf2pf_msg()`, and `adf_enable_pf2vf_comms()`.
Dependencies/integration: depends on PFVF ops for CSR transport, provider callbacks from `adf_pfvf_pf_msg.c`, CRC helpers, and VF bookkeeping in `accel_dev->pf.vf_info[]`. Risks/study notes: response-provider dispatch is sparse and message-size validation is tightly coupled to the block-request encoding limits; this file is the main PF-side state machine for VF init/shutdown/versioning.
