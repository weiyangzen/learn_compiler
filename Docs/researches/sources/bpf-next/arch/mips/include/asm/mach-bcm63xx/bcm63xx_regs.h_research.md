# Research: sources/bpf-next/arch/mips/include/asm/mach-bcm63xx/bcm63xx_regs.h

Source group: `group-000774-3d843a233b4d`
Grouped report: `Docs/researches/groups/group-000774-3d843a233b4d_research.md`

## `sources/bpf-next/arch/mips/include/asm/mach-bcm63xx/bcm63xx_regs.h`
Purpose: master BCM63xx register catalog covering PERF, TIMER, WDT, GPIO, Ethernet/DMA, USB, MPI/PCI, memory controllers, SPI, MISC, PCIE, and OTP. It defines hundreds of offsets/masks used by device implementations, and integrates directly with `bcm63xx_io.h` accessors plus platform registration/reset/clock code. Risks/study: this file mixes SoC-common and SoC-specific semantics, includes typos/fragile names like `USBD_EPNUM_TYPEMAP_DMACH_SHIFT` mismatch, and requires careful pairing with the right CPU variant and register-set base.
