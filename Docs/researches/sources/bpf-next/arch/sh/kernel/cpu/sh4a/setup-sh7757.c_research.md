# Research: sources/bpf-next/arch/sh/kernel/cpu/sh4a/setup-sh7757.c

Source group: `group-000881-0c9b2aeef55a`
Grouped report: `Docs/researches/groups/group-000881-0c9b2aeef55a_research.md`

## `sources/bpf-next/arch/sh/kernel/cpu/sh4a/setup-sh7757.c`
SH7757 board file registering SCIF2-4, TMU0, four DMA engines with different slave maps, SPI/RSPI, EHCI/OHCI USB, and a very large interrupt-controller description with support for IRQ and IRL modes on two pin banks. Key configuration is split across `sh7757_dmae{0..3}_slaves`, shared channel geometry, multiple `platform_device`s, and the layered INTC descriptors used by `plat_irq_setup_pins()`. Dependencies include DMA engine core, USB host drivers, SPI drivers, and the SH interrupt framework. Risks are mostly table-driven correctness: shared IRQ lines, huge interrupt-number space, and many RIIC DMA request IDs make silent miswiring plausible.
