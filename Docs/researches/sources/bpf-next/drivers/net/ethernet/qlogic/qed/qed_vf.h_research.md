# Research: sources/bpf-next/drivers/net/ethernet/qlogic/qed/qed_vf.h

Source group: `group-002623-6baf08a4e173`
Grouped report: `Docs/researches/groups/group-002623-6baf08a4e173_research.md`

## `sources/bpf-next/drivers/net/ethernet/qlogic/qed/qed_vf.h`
- This header defines the VF/PF mailbox ABI for the `qed` SR-IOV path: TLV headers, request/response payloads, capability bits, bulletin-board format, and the `qed_vf_iov` runtime state stored per VF hardware function.
- The most important ABI pieces are `struct channel_tlv`, `struct vfpf_first_tlv`, `struct pfvf_tlv`, the `CHANNEL_TLV_*` enum, and the `union vfpf_tlvs` / `union pfvf_tlvs` containers. `TLV_BUFFER_SIZE` is fixed at 1024 bytes, so request composition in `qed_vf.c` assumes all appended TLVs fit that envelope.
- `struct vfpf_acquire_tlv` and `struct pfvf_acquire_resp_tlv` define the startup negotiation contract: requested resources, FW/HSI versions, doorbell/bar capabilities, queue-qid support, hardware queue/cid mappings, and returned bulletin size. Capability bits such as `VFPF_ACQUIRE_CAP_QUEUE_QIDS` and `PFVF_ACQUIRE_CAP_POST_FW_OVERRIDE` control important compatibility branches in the C file.
- `struct qed_bulletin_content` is the PF-to-VF shared state block. It carries a CRC, version, valid bitmap, MAC/VLAN forcing state, link parameters/state/capabilities snapshots, UDP tunnel ports, and PVID. The layout is effectively firmware ABI and must remain stable.
- `struct qed_vf_iov` is the live VF mailbox context: coherent request/reply buffers, mutex, TLV write cursor, bulletin DMA/shadow state, cached acquire response, legacy-PF flag, per-SB pointers, and doorbell-bar mode.
- Integration is split by `CONFIG_QED_SRIOV`. With SR-IOV enabled, the header exports the VF control APIs used by the rest of `qed`; without it, nearly all entry points become `-EINVAL`/no-op stubs, so callers must tolerate the feature being compiled out.
- Risks and study notes: many fields are explicitly marked deprecated but still required for backward compatibility; queue and status-block limits are hard-coded (`PFVF_MAX_QUEUES_PER_VF`, `PFVF_MAX_SBS_PER_VF`); and this is a good file to read first when mapping any mailbox transaction in `qed_vf.c`.
