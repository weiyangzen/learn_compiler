# Research: sources/bpf-next/arch/sh/kernel/cpu/sh3/setup-sh7720.c

Source group: `group-000880-7b58c75baf2e`
Grouped report: `Docs/researches/groups/group-000880-7b58c75baf2e_research.md`

## `sources/bpf-next/arch/sh/kernel/cpu/sh3/setup-sh7720.c`
- SH7720/SH7721 setup is broader: serial, RTC, TMU, CMT, OHCI host, UDC, and a large SoC interrupt map in the same file. The first half enumerates devices; the second half declares the INTC descriptor.
- Integration highlights are `sh7720_sci_port_ops`, USB host/device platform devices, and `plat_irq_setup_sh3()` for external IRQ lines. Risk is the mixed concerns in one file: device enumeration and interrupt numbering must stay synchronized across multiple subsystems.
