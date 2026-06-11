# Research: sources/bpf-next/arch/sh/kernel/cpu/sh4a/setup-sh7734.c

Source group: `group-000881-0c9b2aeef55a`
Grouped report: `Docs/researches/groups/group-000881-0c9b2aeef55a_research.md`

## `sources/bpf-next/arch/sh/kernel/cpu/sh4a/setup-sh7734.c`
SH7734 setup registers SCIF0-5, I2C0, three TMUs, RTC, early devices, and a complex interrupt-controller model that supports both internal peripherals and external IRQ/IRL pin modes. Important symbols are the many `DECLARE_INTC_DESC*` descriptors, `plat_irq_setup()`, and `plat_irq_setup_pins()` which flips controller state between IRQ and IRL modes by writing `INTC_ICR0` and mask registers. Dependencies are the SH INTC framework and precise external interrupt mode semantics. Risk is high around external pin-mode switching and static vector tables; the file also contains a suspicious `scif5` memory base identical to `scif3`, worth checking against the datasheet.
