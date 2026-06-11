# Research: sources/bpf-next/arch/sh/boards/mach-sh7763rdp/setup.c

Source group: `group-000876-e515f0317eaa`
Grouped report: `Docs/researches/groups/group-000876-e515f0317eaa_research.md`

## `sources/bpf-next/arch/sh/boards/mach-sh7763rdp/setup.c`
Purpose: SH7763RDP platform inventory for NOR flash, SH-Ether, and LCDC plus board-level port setup. Important symbols: flash partitions, `sh7763_eth_pdata`, `sh7760fb_platdata`, `sh7763rdp_setup()` selecting board variant by CPLD ID, forcing USB host mode, configuring LCD/HAC/Ether/MMC-related ports, and `sh7763rdp_devices_setup()`. Dependencies/integration: machine vector ties in `init_sh7763rdp_IRQ`; devices rely on generic `physmap-flash`, `sh7763-gether`, and `sh7760-lcdc`. Risks/study: repeated raw port writes encode the board’s mux topology; SH-Ether uses a shared interrupt event for multiple internal causes.
