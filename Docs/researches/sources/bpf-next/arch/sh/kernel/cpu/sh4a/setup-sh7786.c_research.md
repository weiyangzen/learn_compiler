# Research: sources/bpf-next/arch/sh/kernel/cpu/sh4a/setup-sh7786.c

Source group: `group-000881-0c9b2aeef55a`
Grouped report: `Docs/researches/groups/group-000881-0c9b2aeef55a_research.md`

## `sources/bpf-next/arch/sh/kernel/cpu/sh4a/setup-sh7786.c`
SH7786 bring-up is more advanced: six SCIFs, four TMUs, one DMA engine, EHCI/OHCI, USB PHY initialization, SMP-aware interrupt register tables, subgroup-based SCIF1 IRQ demuxing, and dynamic replacement of `scif1_device` resources when individual sub-IRQs are discoverable. Notable symbols are `sh7786_usb_setup()`, the SMP-capable mask/prio tables using `INTC_SMP_BALANCING`, `sh7786_subgroups[]`, and `sh7786_devices_setup()` which both performs USB init and conditionally de-muxes SCIF1 before registering devices. Dependencies include SMP-aware INTC support, platform USB host drivers, and `intc_irq_lookup()`. Risks are substantial: manual USB PHY bring-up polling, dual early/full registration paths, and runtime mutation of platform resources based on interrupt lookup.
