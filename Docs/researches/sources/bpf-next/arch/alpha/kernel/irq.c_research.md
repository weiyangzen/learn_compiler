# Research: sources/bpf-next/arch/alpha/kernel/irq.c

Source group: `group-000678-a82547cd5dbd`
Grouped report: `Docs/researches/groups/group-000678-a82547cd5dbd_research.md`

## `sources/bpf-next/arch/alpha/kernel/irq.c`
Purpose: generic Alpha IRQ bookkeeping and top-level device IRQ dispatch helper.
Important symbols: `irq_err_count`, per-CPU `irq_pmi_count`, `ack_bad_irq`, `irq_select_affinity`, `arch_show_interrupts`, `handle_irq`.
Dependencies/integration: uses generic Linux IRQ descriptors/chips; `handle_irq` wraps `generic_handle_irq_desc` with `irq_enter/irq_exit`.
Risks/study notes: invalid IRQ logging is rate-limited only by a small static `illegal_count`; SMP affinity selection is opt-out when a user affinity was set.
