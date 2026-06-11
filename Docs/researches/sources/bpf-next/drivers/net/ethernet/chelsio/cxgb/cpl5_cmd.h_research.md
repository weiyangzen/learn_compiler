# Research: sources/bpf-next/drivers/net/ethernet/chelsio/cxgb/cpl5_cmd.h

Source group: `group-002427-458f57d99f2a`
Grouped report: `Docs/researches/groups/group-002427-458f57d99f2a_research.md`

## `sources/bpf-next/drivers/net/ethernet/chelsio/cxgb/cpl5_cmd.h`
Protocol/ABI header for Chelsio CPL5 commands and replies. It defines the command opcodes, error codes, helper macros, and binary layouts for control/data messages exchanged with the adapter.

Important symbols/configuration: `enum CPL_opcode`, `enum CPL_error`, `MK_OPCODE_TID()`, `GET_TID()`, `union opcode_tid`; large family of request/reply structs such as `cpl_pass_open_req`, `cpl_act_open_req`, `cpl_rx_data`, `cpl_tx_pkt`, `cpl_tx_pkt_lso`, `cpl_l2t_*`, `cpl_rte_*`, `cpl_smt_*`.

Dependencies/integration: uses endian guards from `<asm/byteorder.h>` and is consumed by the Chelsio transport/offload code to encode/decode firmware or adapter messages. It is an ABI definition, not ordinary internal structs.

Risks: extremely layout-sensitive; endian-conditioned bitfields and network byte order fields must match hardware/firmware exactly. The comment on `struct cpl_tx_pkt` explicitly calls out alignment constraints, which is a sign that packing assumptions are part of the interface.

Study notes: read this like a wire-format spec. The opcode/TID helpers and the TX/RX packet command structs are the best anchors before studying the actual `cxgb` transport code.
