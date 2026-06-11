# Research: sources/bpf-next/arch/mips/include/asm/mach-bcm63xx/board_bcm963xx.h

Source group: `group-000774-3d843a233b4d`
Grouped report: `Docs/researches/groups/group-000774-3d843a233b4d_research.md`

## `sources/bpf-next/arch/mips/include/asm/mach-bcm63xx/board_bcm963xx.h`
Purpose: board-description struct for BCM963xx machines. `struct board_info` binds expected CPU ID, device-presence bits, Ethernet/switch/USB platform data, LED GPIO descriptions, and PHY reset GPIOs, integrating board matching with per-device registration. Risks/study: bitfield-based feature flags and fixed `leds[5]`/`name[16]` sizes constrain extensibility.
