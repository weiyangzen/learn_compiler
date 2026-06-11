# Research: sources/bpf-next/arch/arm/mach-s3c/devs.c

Source group: `group-000709-778c7643123b`
Grouped report: `Docs/researches/groups/group-000709-778c7643123b_research.md`

## `sources/bpf-next/arch/arm/mach-s3c/devs.c`
Defines the bulk of legacy Samsung platform devices and platdata helpers: framebuffer, HSMMC0-3, I2C0/1, keypad, PWM, OHCI, HSOTG, and SPI0. Dependencies are many subsystem-specific platdata structs and helper callbacks; the main study note is that `s3c_set_platdata()` is the common pattern for cloning initdata into persistent device-owned memory.
