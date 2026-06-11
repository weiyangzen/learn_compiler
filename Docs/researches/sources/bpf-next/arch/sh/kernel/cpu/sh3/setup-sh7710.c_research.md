# Research: sources/bpf-next/arch/sh/kernel/cpu/sh3/setup-sh7710.c

Source group: `group-000880-7b58c75baf2e`
Grouped report: `Docs/researches/groups/group-000880-7b58c75baf2e_research.md`

## `sources/bpf-next/arch/sh/kernel/cpu/sh3/setup-sh7710.c`
- SH7710/SH7712 setup: defines INTC tables for DMAC/SCIF/SIOF/etc. and registers SCIF0/1, TMU, and RTC devices. `plat_irq_setup()` registers the SoC-specific controller plus shared SH3 external IRQ support.
- Dependencies include `sh-sci`, `sh-tmu-sh3`, `sh-rtc`, and `evt2irq()`. Study note: `IPSEC` vector is `#ifdef CONFIG_CPU_SUBTYPE_SH7710`, so SH7712 reuses most of the file with a smaller interrupt surface.
