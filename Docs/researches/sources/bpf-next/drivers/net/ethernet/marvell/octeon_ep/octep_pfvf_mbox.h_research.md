# Research: sources/bpf-next/drivers/net/ethernet/marvell/octeon_ep/octep_pfvf_mbox.h

Source group: `group-002531-34194a25e13e`
Grouped report: `Docs/researches/groups/group-002531-34194a25e13e_research.md`

## `sources/bpf-next/drivers/net/ethernet/marvell/octeon_ep/octep_pfvf_mbox.h`
Purpose: PF/VF mailbox wire-format and protocol constants for the PF side. Key symbols/config: opcode/version/type/status enums, flags like `OCTEON_PFVF_FLAG_MAC_SET_BY_PF`, fragmentation constants, and packed union `octep_pfvf_mbox_word` that encodes every command/response in one 64-bit word. Dependencies/integration: this is the ABI contract mirrored by the VF driver’s mailbox code. Risks/study notes: packed bitfields, 48-bit payload fields, and fixed 6-byte fragment payloads are hardware/firmware ABI, so even small layout drift is high-risk.
