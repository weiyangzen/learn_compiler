# Research: sources/bpf-next/drivers/irqchip/irq-bcm2836.c

Source group: `group-002057-04eee9778431`
Grouped report: `Docs/researches/groups/group-002057-04eee9778431_research.md`

## `sources/bpf-next/drivers/irqchip/irq-bcm2836.c`
- Purpose: BCM2836 local interrupt controller driver for per-CPU timers, PMU, GPU-fast interrupt, mailbox/IPI delivery, and local timer frequency setup.
- Important symbols: `bcm2836_map()` assigns different `irq_chip`s by hwirq type; `intc.base` and `intc.domain`; SMP-only `ipi_domain`.
- Core flow: root handler reads `LOCAL_IRQ_PENDING0 + 4*cpu` and dispatches the first set local interrupt. Timer and PMU chips mask/unmask by writing CPU-local routing/control registers.
- SMP/IPI path: mailbox0 local IRQ is mapped as a chained interrupt, `bcm2836_arm_irqchip_handle_ipi()` clears and dispatches mailbox bits through a separate IPI domain, and `set_smp_ipi_range()` publishes the 32 mailbox bits as Linux IPIs.
- Integration: `bcm2836_arm_irqchip_l1_intc_of_init()` maps local registers, fixes timer frequency scaling, creates a wired domain up to `LAST_IRQ`, runs SMP init, then installs the top-level handler.
- Risks/study notes: GPU chip mask/unmask are empty, so policy is effectively handled elsewhere; only the first pending local IRQ is handled per entry; effective affinity handling in the PMU/timer path is entirely per-CPU and not generic-balanced.
