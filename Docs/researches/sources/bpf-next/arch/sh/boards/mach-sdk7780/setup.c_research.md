# Research: sources/bpf-next/arch/sh/boards/mach-sdk7780/setup.c

Source group: `group-000876-e515f0317eaa`
Grouped report: `Docs/researches/groups/group-000876-e515f0317eaa_research.md`

## `sources/bpf-next/arch/sh/boards/mach-sdk7780/setup.c`
Purpose: SDK7780 platform registration and early board print/pinmux work. Important symbols: heartbeat and SMC91x platform devices, `sdk7780_setup()` reading FPGA version/date registers and clearing `GPIO_PECR` for PCIC pinmux, and `sdk7780_devices_setup()` registering devices. Dependencies/integration: machine vector ties in setup and IRQ init. Risks/study: the printed version/date fields are purely informational; most board behavior is just static device publication.
