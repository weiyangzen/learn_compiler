# Research: sources/bpf-next/arch/powerpc/platforms/512x/mpc5121_ads_cpld.c

Source group: `group-000841-60ba63614837`
Grouped report: `Docs/researches/groups/group-000841-60ba63614837_research.md`

## `sources/bpf-next/arch/powerpc/platforms/512x/mpc5121_ads_cpld.c`
Purpose: interrupt-controller driver for the ADS CPLD PIC, implemented as a cascaded irqdomain above the SoC PIC. Important symbols: `struct cpld_pic`, MMIO base `cpld_regs`, mapping helpers `irq_to_pic_mask/bit`, IRQ chip ops, `cpld_pic_get_irq()` for first-unmasked-pending-bit decode, chained handler `cpld_pic_cascade()`, and setup entry points `mpc5121_ads_cpld_map()` / `mpc5121_ads_cpld_pic_init()`. Dependencies are OF MMIO/IRQ parsing and generic IRQ-domain APIs. Integration role: board init maps the CPLD early, then later installs a 16-line linear irqdomain and a chained parent IRQ. Risks/study notes: only mask/unmask/ack are implemented, with fixed routing and ignored-status masks baked into constants; correctness depends on hardware register layout matching comments exactly.
