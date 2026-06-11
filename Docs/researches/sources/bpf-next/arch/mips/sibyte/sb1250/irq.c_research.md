# Research: sources/bpf-next/arch/mips/sibyte/sb1250/irq.c

Source group: `group-000798-49ddcce52682`
Grouped report: `Docs/researches/groups/group-000798-49ddcce52682_research.md`

## `sources/bpf-next/arch/mips/sibyte/sb1250/irq.c`
- Purpose/integration: low-level interrupt-controller support for SB1250 IMR hardware. It sets IRQ chip ops, CPU affinity handling, interrupt mapping/masking, and platform dispatch from CP0 pending bits into Linux IRQ numbers.
- Key symbols/deps: `sb1250_irq_owner[]` tracks physical CPU ownership; `sb1250_mask_irq()`/`sb1250_unmask_irq()` serialize IMR updates with `sb1250_imr_lock`; `sb1250_set_affinity()` migrates an interrupt between CPUs; `arch_init_irq()` programs IMR routing and mailbox exceptions; `plat_irq_dispatch()` handles CPU timer/perf/mailbox/IP2 cascades.
- Risks/study notes: LDT handling in `ack_sb1250_irq()` clears status on all CPUs and emits EOI, so review it together with any HT/LDT bridge setup. Dispatch uses `fls64(mask) - 1`, so highest pending IMR bit wins.
