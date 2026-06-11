# Research: sources/bpf-next/drivers/net/ethernet/freescale/enetc/enetc_msg.c

Source group: `group-002453-a998e19a65d5`
Grouped report: `Docs/researches/groups/group-002453-a998e19a65d5_research.md`

## `sources/bpf-next/drivers/net/ethernet/freescale/enetc/enetc_msg.c`
- Purpose: PF-side SR-IOV mailbox transport for VF-to-PF management commands.
- Important symbols/configuration: `enetc_msg_psi_init()` allocates per-VF DMA mailboxes, installs the SI interrupt handler, and enables message-receive interrupts; `enetc_msg_task()` drains `ENETC_PSIMSGRR`, dispatches with `enetc_msg_handle_rxmsg()`, and writes completion status back; `enetc_msg_alloc_mbx()` programs the receive buffer addresses exposed to VFs.
- Dependencies/integration: used from PF SR-IOV configuration in `enetc_pf.c`; command decode is implemented there as well; relies on SI MSI-X vector 0 and register definitions from `enetc_hw.h`.
- Risks/study notes: workqueue-based processing avoids doing mailbox handling in IRQ context; there is no broad command surface here, only transport and dispatch; error recovery is simple, mostly by returning message status and freeing buffers on teardown.
