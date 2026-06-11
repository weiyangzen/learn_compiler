# Research: sources/bpf-next/include/linux/avf/virtchnl.h

Source group: `group-003744-8c3cf0fbc314`
Grouped report: `Docs/researches/groups/group-003744-8c3cf0fbc314_research.md`

## `sources/bpf-next/include/linux/avf/virtchnl.h`
- Purpose: ABI header for Intel AVF VF↔PF virtchnl messaging. It defines opcode space, message payload structs, feature/capability flags, and the inline validator `virtchnl_vc_validate_vf_msg()`.
- Important symbols: `enum virtchnl_ops` is the protocol surface; `enum virtchnl_status_code` is the return domain; `VIRTCHNL_CHECK_STRUCT_LEN`/`VIRTCHNL_CHECK_UNION_LEN` enforce wire-layout sizes at compile time; `virtchnl_struct_size()` handles legacy/flexible-array sizing; `VF_IS_V10/VF_IS_V11` gates versioned behavior.
- Configuration and dependencies: uses kernel bit helpers (`BIT`, `BIT_ULL`), `struct_size()`, `_Generic`, and endianness/network types from `if_ether.h`. Many structs are clearly wire-format sensitive and padded explicitly.
- Integration role: this is a contract header shared across VF/PF drivers. Queue setup (`virtchnl_txq_info`, `virtchnl_rxq_info`), RSS/FDIR/PTP/QoS/VLAN offload negotiation, RDMA IRQ mapping, and event delivery all hang off this file.
- Risks: protocol stability is the main risk. Legacy size macros (`*_LEGACY_SIZEOF`) and flexible array sizing must stay aligned with older firmware/driver behavior. `virtchnl_vc_validate_vf_msg()` rejects zero-element variable payloads and exact-length mismatches, so any producer-side padding/version drift becomes a hard failure. Bitfield use in `virtchnl_rxq_info` and many reserved/pad fields mean compiler/layout assumptions matter.
- Study notes: follow the init path encoded in comments: `VERSION` → `RESET_VF` → `GET_VF_RESOURCES` → queue/IRQ config → enable queues. For deeper study, map each opcode to its request struct and note which responses are implicit, external-buffer based, or event-driven.
