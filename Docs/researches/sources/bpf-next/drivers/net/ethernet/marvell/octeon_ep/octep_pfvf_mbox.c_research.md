# Research: sources/bpf-next/drivers/net/ethernet/marvell/octeon_ep/octep_pfvf_mbox.c

Source group: `group-002531-34194a25e13e`
Grouped report: `Docs/researches/groups/group-002531-34194a25e13e_research.md`

## `sources/bpf-next/drivers/net/ethernet/marvell/octeon_ep/octep_pfvf_mbox.c`
Purpose: PF-side PF/VF mailbox command processor and notification sender. Key symbols/config: protocol version table `pfvf_cmd_versions`, per-opcode handlers like `octep_pfvf_set_mtu()`, `octep_pfvf_get_fw_info()`, `octep_pfvf_set_offloads()`, bulk-data helper `octep_pfvf_pf_get_data()`, async work entry `octep_pfvf_mbox_work()`, and notification bridge `octep_pfvf_notify()`. Dependencies/integration: translates VF mailbox requests into firmware control operations via `octep_ctrl_net_*`, stores negotiated VF state in `oct->vf_info[]`, and uses `oct->hw_ops.setup_mbox_regs()` plus MMIO mailbox registers configured elsewhere. Risks/study notes: version gating is manual and table-driven, only selected opcodes support fragmented bulk reads, mailbox allocation is one queue per VF (`ring = rings_per_vf * i`), and fixed buffer sizing (`MAX_VF_PF_MBOX_DATA_SIZE`) makes protocol growth ABI-sensitive.
