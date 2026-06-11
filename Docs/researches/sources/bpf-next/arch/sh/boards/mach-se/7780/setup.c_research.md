# Research: sources/bpf-next/arch/sh/boards/mach-se/7780/setup.c

Source group: `group-000876-e515f0317eaa`
Grouped report: `Docs/researches/groups/group-000876-e515f0317eaa_research.md`

## `sources/bpf-next/arch/sh/boards/mach-se/7780/setup.c`
Purpose: SE7780 board setup, heartbeat/SMC91x device registration, LED banner output, GPIO muxing, and iVDR power-on. Important symbols: LED display writes spelling “SH-Linux”, `FPGA_REQSEL` programming for PCI REQ/GNT routing, and GPIO register writes (`GPIO_PECR`, `GPIO_PHCR`, `GPIO_PMSELR`). Dependencies/integration: paired with the IRQ setup file and generic `smc91x`/heartbeat drivers. Risks/study: visible functionality is mostly hardware routing and status display; misconfigured request/grant mapping would affect downstream PCI devices.
