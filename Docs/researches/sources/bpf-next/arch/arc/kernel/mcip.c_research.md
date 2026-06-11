# Research: sources/bpf-next/arch/arc/kernel/mcip.c

Source group: `group-000682-89e8886bfc52`
Grouped report: `Docs/researches/groups/group-000682-89e8886bfc52_research.md`

## `sources/bpf-next/arch/arc/kernel/mcip.c`
This file contains two related subsystems built around ARC ARConnect/MCIP: SMP platform ops for IPIs/debug/GFRC coordination, and the ARCv2 Interrupt Distribution Unit (IDU) irqchip. SMP code provides `plat_smp_ops` methods like `ipi_send`, `ipi_clear`, and per-CPU setup; IDU code manages common external IRQ routing, affinity, masking, and cascade handling from core IRQs. It depends on MCIP command registers, raw spinlocks, root irqdomains, and SMP config. Risks: shared hardware command interface requires strict serialization, and IRQ affinity/distribution mode logic directly affects delivery correctness.
