# Research: sources/bpf-next/drivers/net/ethernet/qlogic/netxen/netxen_nic_ctx.c

Source group: `group-002612-ae69d9cceeb1`
Grouped report: `Docs/researches/groups/group-002612-ae69d9cceeb1_research.md`

## `sources/bpf-next/drivers/net/ethernet/qlogic/netxen/netxen_nic_ctx.c`
- Purpose: implements firmware command submission/polling, Rx/Tx context creation/destruction, coherent ring/context allocation, PHY/MTU control commands, and minidump template setup.
- Important symbols: `netxen_issue_cmd`, `netxen_poll_rsp`, `nx_fw_cmd_create_rx_ctx`, `nx_fw_cmd_create_tx_ctx`, `netxen_alloc_hw_resources`, `netxen_free_hw_resources`, `netxen_setup_minidump`, and static register tables `ctx_addr_sig_regs` / `recv_crb_registers`.
- Dependencies: DMA coherent allocation, register macros from `netxen_nic_hdr.h`, adapter access wrappers, API semaphore locking, and revision checks (`NX_IS_REVISION_P2`).
- Integration role: this is the firmware-facing control plane behind device bring-up/reset and several ethtool operations. It translates driver ring allocations into mailbox structures or legacy CRB programming depending on chip revision.
- Risks: command polling can hold the API lock for up to `NX_OS_CRB_RETRY_COUNT` ms; context setup has many staged coherent allocations and split cleanup paths; `netxen_get_minidump_template` logs mismatches but still returns success, so later checksum validation is the real safeguard.
- Study notes: newer hardware returns CRB producer/consumer register addresses in DMA responses; older P2 devices use hardcoded register tables and a signature register write to publish context memory.
