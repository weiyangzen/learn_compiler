# Research: sources/bpf-next/arch/powerpc/platforms/chrp/pegasos_eth.c

Source group: `group-000844-a25e11f9a629`
Grouped report: `Docs/researches/groups/group-000844-a25e11f9a629_research.md`

## `sources/bpf-next/arch/powerpc/platforms/chrp/pegasos_eth.c`
Purpose: late platform-device registration for Pegasos II’s Marvell MV64361 Ethernet block, including SRAM ring-buffer enablement.

Important symbols/configuration: static platform devices for shared regs, MDIO (`orion-mdio`), and one Ethernet port (`eth_port1_device`), plus `Enable_SRAM()` which programs bridge registers to expose integrated SRAM to the Ethernet engine.

Dependencies: `mv643xx_eth` platform data definitions, PCI presence check for MV64360, direct MMIO register programming.

Integration role: synthesizes non-DT platform devices/resources for on-board Ethernet on Pegasos II systems.

Risks: hard-coded physical register windows and IRQ number 9. `platform_add_devices()` happens before SRAM enable attempt; failure downgrades SRAM settings after registration, so consumers must tolerate zeroed SRAM fields.

Study notes: useful example of older board code compensating for incomplete firmware descriptions by hand-creating devices.
