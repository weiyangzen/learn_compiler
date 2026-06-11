# Research: sources/bpf-next/arch/sh/boards/mach-se/770x/setup.c

Source group: `group-000876-e515f0317eaa`
Grouped report: `Docs/researches/groups/group-000876-e515f0317eaa_research.md`

## `sources/bpf-next/arch/sh/boards/mach-se/770x/setup.c`
Purpose: SolutionEngine 770x Super I/O configuration and device inventory. Important symbols: `smsc_setup()` enters SMSC config mode and programs FDC/COM1/COM2/RTC/AUXIO, CF IDE and heartbeat platform devices, optional SH771x Ethernet devices, and `se_devices_setup()` calling `mrshpc_setup_windows()`. Dependencies/integration: depends on the SMSC37C93x programming interface and MR-SHPC window setup. Risks/study: this file mixes legacy PC-style Super I/O setup with SH board resources; misprogramming the SMSC config path can break multiple peripherals at once.
