# Research: sources/bpf-next/arch/sh/kernel/cpu/sh4a/setup-sh7763.c

Source group: `group-000881-0c9b2aeef55a`
Grouped report: `Docs/researches/groups/group-000881-0c9b2aeef55a_research.md`

## `sources/bpf-next/arch/sh/kernel/cpu/sh4a/setup-sh7763.c`
SH7763 setup for three SCIFs, RTC, OHCI and USB function devices, two TMUs, plus interrupt-controller configuration including external IRQ and IRL modes. Important symbols are the simple device array and the multi-descriptor INTC setup (`intc_desc`, `intc_irq_desc`, `intc_irl*`). Dependencies are standard platform-device APIs and USB OHCI platform data. Study note: compared with later SoCs, this file is lighter on multimedia devices but still uses grouped interrupt priorities and shared RTC/USBF vectors; those shared vectors are the main correctness risk.
