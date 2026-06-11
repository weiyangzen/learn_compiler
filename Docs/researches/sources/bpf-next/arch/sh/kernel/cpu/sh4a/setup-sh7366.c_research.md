# Research: sources/bpf-next/arch/sh/kernel/cpu/sh4a/setup-sh7366.c

Source group: `group-000881-0c9b2aeef55a`
Grouped report: `Docs/researches/groups/group-000881-0c9b2aeef55a_research.md`

## `sources/bpf-next/arch/sh/kernel/cpu/sh4a/setup-sh7366.c`
Equivalent SoC setup for SH7366 with SCIF, I2C, USB host (`r8a66597_hcd`), UIO media blocks, timers, and a full interrupt-controller table. Notable differences from SH7343 are the USB host device with trigger-low IRQ flags, only one SCIF port, and `plat_mem_setup()` currently left as a TODO. Integration role is to publish all built-in peripherals and IRQ topology to generic drivers. Risks include the stubbed memory setup, static interrupt-priority tables, and reliance on `platform_resource_setup_memory()` for UIO buffers.
