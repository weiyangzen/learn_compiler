# Research: sources/bpf-next/arch/sh/kernel/cpu/sh4a/smp-shx3.c

Source group: `group-000881-0c9b2aeef55a`
Grouped report: `Docs/researches/groups/group-000881-0c9b2aeef55a_research.md`

## `sources/bpf-next/arch/sh/kernel/cpu/sh4a/smp-shx3.c`
Implements SH-X3 SMP hooks: CPU discovery, boot vector programming, IPI delivery/acknowledgement, and CPU hotplug preparation. Key symbols are `STBCR_REG/RESET_REG`, `ipi_interrupt_handler()`, `shx3_start_cpu()`, `shx3_send_ipi()`, and the exported `plat_smp_ops`; `register_shx3_cpu_notifier()` wires `shx3_cpu_prepare()` into CPU hotplug state. Dependencies are the generic Linux SMP/CPUHP layers, hard-coded IPI IRQ numbers (`104 + i`), and SH-X3 reset/standby registers. Risks are fixed assumptions about up to four CPUs, no runtime core-count probing, and direct use of boot vector/reset registers with minimal error handling.
