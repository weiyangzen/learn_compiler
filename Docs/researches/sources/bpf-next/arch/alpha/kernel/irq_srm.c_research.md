# Research: sources/bpf-next/arch/alpha/kernel/irq_srm.c

Source group: `group-000678-a82547cd5dbd`
Grouped report: `Docs/researches/groups/group-000678-a82547cd5dbd_research.md`

## `sources/bpf-next/arch/alpha/kernel/irq_srm.c`
Purpose: interrupt masking/unmasking via SRM console PAL services on systems where SRM owns interrupt control.
Important symbols: `srm_irq_lock`, `srm_enable_irq`, `srm_disable_irq`, `init_srm_irqs`, `srm_device_interrupt`.
Dependencies/integration: uses `cserve_ena`/`cserve_dis` assembly stubs from `head.S`; installs a simple level IRQ chip for vectors starting at 16.
Risks/study notes: spinlock exists because PALcode SMP safety is uncertain; vector-to-IRQ translation in `srm_device_interrupt` is a fixed arithmetic decode.
