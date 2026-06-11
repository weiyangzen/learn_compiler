# Research: sources/bpf-next/arch/mips/include/asm/mach-au1x00/au1xxx_eth.h

Source group: `group-000773-2d9c738f69f9`
Grouped report: `Docs/researches/groups/group-000773-2d9c738f69f9_research.md`

## `sources/bpf-next/arch/mips/include/asm/mach-au1x00/au1xxx_eth.h`
Small platform-data header for Alchemy Ethernet MACs. `struct au1000_eth_platform_data` captures PHY addressing/search policy, IRQ, bus ID, static config, and the MAC address; `au1xxx_override_eth_cfg()` allows board code to override defaults. Integration role is board-to-MAC driver configuration. Study note: this file is only about external PHY topology, not MAC registers.
