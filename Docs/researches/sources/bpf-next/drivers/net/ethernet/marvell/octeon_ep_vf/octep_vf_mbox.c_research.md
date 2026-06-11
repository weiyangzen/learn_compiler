# Research: sources/bpf-next/drivers/net/ethernet/marvell/octeon_ep_vf/octep_vf_mbox.c

Source group: `group-002531-34194a25e13e`
Grouped report: `Docs/researches/groups/group-002531-34194a25e13e_research.md`

## `sources/bpf-next/drivers/net/ethernet/marvell/octeon_ep_vf/octep_vf_mbox.c`
Purpose: VF-side mailbox client for PF coordination, including version negotiation, synchronous commands, fragmented bulk reads, and async notification handling. Key symbols/config: `pfvf_cmd_versions`, `octep_vf_mbox_send_cmd()`, `__octep_vf_mbox_send_cmd()`, `octep_vf_mbox_bulk_read()`, wrappers for MTU/MAC/link/offloads/FW-info, and `octep_vf_mbox_work()` which updates carrier state from PF notifications. Dependencies/integration: depends on mailbox register setup in chip backends, uses the shared 64-bit mailbox union ABI, and is the VF’s control plane for link state and capabilities. Risks/study notes: synchronous command completion is detected by polling for the write register to change from the command value, bulk-read storage is capped at `OCTEP_PFVF_MBOX_MAX_DATA_BUF_SIZE` (`320`) while the PF side advertises a larger config buffer, and there is little defensive validation of returned bulk lengths.
