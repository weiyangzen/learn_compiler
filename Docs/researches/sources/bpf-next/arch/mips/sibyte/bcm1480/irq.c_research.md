# Research: sources/bpf-next/arch/mips/sibyte/bcm1480/irq.c

Source group: `group-000797-d915b358bea5`
Grouped report: `Docs/researches/groups/group-000797-d915b358bea5_research.md`

## `sources/bpf-next/arch/mips/sibyte/bcm1480/irq.c`
- Purpose: BCM1480 interrupt-controller implementation with IMR masking, affinity, HT/LDT acking, mailbox/IPI support, and CPU interrupt dispatch.
- Key symbols: `bcm1480_irq_owner[]`, `bcm1480_mask_irq()`, `bcm1480_unmask_irq()`, `bcm1480_set_affinity()`, `ack_bcm1480_irq()`, `bcm1480_irq_type`, `init_bcm1480_irqs()`, `arch_init_irq()`, `dispatch_ip2()`, `plat_irq_dispatch()`.
- Dependencies/integration: programs per-CPU IMR map/mask registers, maps most interrupts to IP2, mailboxes to IP3, timers to IP4, and integrates with SMP mailbox handling from `smp.c`.
- Risks/study notes: `dispatch_ip2()` has asymmetric logic between high and low halves and only visibly checks `mask_l` when `mask_h == 1`; low-half delivery behavior is worth verifying carefully. Affinity moves ownership between physical CPUs by rewriting IMRs under a raw spinlock.
