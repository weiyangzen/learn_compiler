# Research: sources/bpf-next/drivers/net/ethernet/huawei/hinic3/hinic3_eqs.c

Source group: `group-002471-765f9ab20320`
Grouped report: `Docs/researches/groups/group-002471-765f9ab20320_research.md`

## `sources/bpf-next/drivers/net/ethernet/huawei/hinic3/hinic3_eqs.c`
Implements AEQ/CEQ lifecycle, interrupt handling, consumer index updates, page programming, and callback dispatch. Important pieces are the descriptor/control bitfields, `set_eq_cons_idx`, `aeq_irq_handler`/`ceq_irq_handler`, `init_eq`/`remove_eq`, and the mgmt-CPU path for CEQ control via `hinic3_set_ceq_ctrl_reg`. It depends on CSR access, queue-page allocation, mailbox mgmt commands, Linux IRQ/workqueue APIs, and `hinic3_hwdev`; it is the event backbone for mailbox, mgmt, and cmdq completion routing. Risks include callback registration races from `spin_lock_init` inside register functions, possible confusion around wrapped-bit polarity/endian-swapping, and use of `disable_work_sync` on `work_struct`; study note: read this together with `hinic3_eqs.h`, `hinic3_mbox.c`, and `hinic3_hwdev.c`.
