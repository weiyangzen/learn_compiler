# Research: sources/bpf-next/drivers/irqchip/irq-sa11x0.c

Source group: `group-002061-fd08865ecdb5`
Grouped report: `Docs/researches/groups/group-002061-fd08865ecdb5_research.md`

## `sources/bpf-next/drivers/irqchip/irq-sa11x0.c`
- Purpose: SA11x0 root interrupt controller with simple mask/unmask handling and syscore suspend/resume save/restore.
- Important symbols: `sa1100_mask_irq()`/`unmask_irq()` update `ICMR`; `sa1100_set_wake()` delegates to `sa11x0_sc_set_wake()`; `sa1100_handle_irq()` loops on `ICIP & ICMR` and dispatches the first set bit; `sa1100irq_suspend()/resume()` cache `ICMR/ICLR/ICCR`.
- Dependencies/config: root exception handler installation, simple irqdomain, syscore ops, SA11x0-specific wakeup support.
- Integration role: early non-DT init maps controller registers, disables/modes all IRQs, creates a 32-line domain, and becomes the CPU’s root IRQ handler.
- Risks: ACK is implemented as mask for normal interrupts because only GPIOs need explicit clearing elsewhere; suspend masks GPIO-based interrupts by keeping only upper bits in `ICMR`; this path is non-DT and globally singleton.
- Study notes: the file is intentionally minimal; the suspend behavior is the main hardware-specific wrinkle.
