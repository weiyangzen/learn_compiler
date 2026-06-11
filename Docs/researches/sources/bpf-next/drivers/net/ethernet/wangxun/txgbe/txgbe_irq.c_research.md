# Research: sources/bpf-next/drivers/net/ethernet/wangxun/txgbe/txgbe_irq.c

Source group: `group-002674-12617b4e11ea`
Grouped report: `Docs/researches/groups/group-002674-12617b4e11ea_research.md`

## `sources/bpf-next/drivers/net/ethernet/wangxun/txgbe/txgbe_irq.c`
- TXGBE interrupt plumbing. It separates queue MSI-X IRQs from a threaded miscellaneous IRQ domain that fans out link, GPIO/module, VF mailbox, and PTP events.
- Key routines: `txgbe_irq_enable`, `txgbe_request_queue_irqs`, `txgbe_setup_misc_irq`, `txgbe_misc_irq_handle`, `txgbe_misc_irq_thread_fn`, `txgbe_free_misc_irq`.
- Depends on `irqdomain`, common ISR helpers like `wx_msix_clean_rings`, mailbox task `wx_msg_task`, and AML GPIO interrupt handling.
- Risks/study notes: misc IRQ handling differs significantly between MSI-X and MSI/legacy. Nested IRQ-domain setup is nontrivial and failure cleanup spans multiple layers. VF mailbox handling is done in top-half for MSI-X before waking the thread.
