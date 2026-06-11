# Research: sources/bpf-next/drivers/crypto/intel/qat/qat_common/adf_pfvf_vf_proto.c

Source group: `group-001242-76b45e148387`
Grouped report: `Docs/researches/groups/group-001242-76b45e148387_research.md`

## `sources/bpf-next/drivers/crypto/intel/qat/qat_common/adf_pfvf_vf_proto.c`
Purpose/role: VF-side protocol engine for sending requests, waiting for PF replies, fetching block-message bytes/CRC, and handling inbound PF notifications/responses. Important symbols: `adf_send_vf2pf_msg()`, `adf_send_vf2pf_req()`, `adf_send_vf2pf_blkmsg_req()`, `adf_handle_pf2vf_msg()`, `adf_recv_and_handle_pf2vf_msg()`, and `adf_enable_vf2pf_comms()`.
Dependencies/integration: depends on PFVF ops transport, completions, CRC helpers, and higher-level VF handlers like `adf_pf2vf_handle_pf_restarting()`. Risks/study notes: only one outstanding response is tracked in `accel_dev->vf.response`, block messages are fetched byte-by-byte with retry loops, and CRC verification is the main integrity check.
