# Research: sources/bpf-next/drivers/net/ethernet/marvell/octeon_ep_vf/octep_vf_mbox.h

Source group: `group-002531-34194a25e13e`
Grouped report: `Docs/researches/groups/group-002531-34194a25e13e_research.md`

## `sources/bpf-next/drivers/net/ethernet/marvell/octeon_ep_vf/octep_vf_mbox.h`
Purpose: VF-side mailbox protocol definitions mirrored from the PF/VF ABI. Key symbols/config: opcode/type/status/version enums, timeouts, max fragment sizes, packed union `octep_pfvf_mbox_word`, and prototypes for all VF mailbox helpers. Dependencies/integration: consumed by `octep_vf_main.c`, `octep_vf_mbox.c`, and indirectly must stay in lockstep with the PF mailbox definitions. Risks/study notes: protocol definitions are duplicated rather than shared with the PF header, so ABI drift between PF and VF sources is a concrete maintenance risk.
