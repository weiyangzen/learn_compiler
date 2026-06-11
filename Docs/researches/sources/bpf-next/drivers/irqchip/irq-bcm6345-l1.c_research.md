# Research: sources/bpf-next/drivers/irqchip/irq-bcm6345-l1.c

Source group: `group-002057-04eee9778431`
Grouped report: `Docs/researches/groups/group-002057-04eee9778431_research.md`

## `sources/bpf-next/drivers/irqchip/irq-bcm6345-l1.c`
- Purpose: Broadcom BCM6345-style SMP-aware level-1 interrupt controller with per-CPU enable/status register banks and software-managed affinity.
- Important symbols: `bcm6345_l1_chip` holds CPU instances, word count, cpumask, and a global lock; `bcm6345_l1_cpu` keeps per-CPU mapped registers and `enable_cache`.
- Core flow: chained handler scans each word’s `status & enable` and dispatches child IRQs. Mask/unmask update `enable_cache` and rewrite the CPU-specific enable register selected by `cpu_for_irq()`.
- Affinity: `bcm6345_l1_set_affinity()` migrates an IRQ between CPUs by masking on the old CPU, updating affinity, then unmasking on the new CPU if it had been enabled.
- DT/integration: each CPU gets a separate `reg` and parent IRQ index via `bcm6345_l1_init_one()`. The main init probes all possible CPUs, builds a domain sized to `n_words * 32`, and maps children as `handle_percpu_irq` with single-target semantics.
- Risks/study notes: initialization can partially succeed on some CPUs and continue; missing cleanup paths for `request_mem_region()` reservations; semantics assume one CPU target at a time even though parent interrupts are chained per CPU.
