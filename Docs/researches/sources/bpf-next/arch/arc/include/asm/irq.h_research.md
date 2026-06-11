# Research: sources/bpf-next/arch/arc/include/asm/irq.h

Source group: `group-000681-c75cdfa34ecb`
Grouped report: `Docs/researches/groups/group-000681-c75cdfa34ecb_research.md`

## `sources/bpf-next/arch/arc/include/asm/irq.h`
Defines `NR_IRQS`, ARCv2-specific IPI/softirq/first-external IRQ numbers, and declares `arc_init_IRQ` / `arch_do_IRQ`. Integration role is the architecture IRQ namespace. Risk is platform/IDU sizing assumptions being baked into `NR_IRQS=512`.
