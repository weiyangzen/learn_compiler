# Research: sources/bpf-next/arch/mips/include/asm/mach-bcm47xx/bcm47xx.h

Source group: `group-000773-2d9c738f69f9`
Grouped report: `Docs/researches/groups/group-000773-2d9c738f69f9_research.md`

## `sources/bpf-next/arch/mips/include/asm/mach-bcm47xx/bcm47xx.h`
Core BCM47xx platform identity header. It defines the bus-type enum (`SSB` vs `BCMA` depending on config), a tagged union holding the active bus object, global bus/bus-type externs, and `bcm47xx_set_system_type()`. Dependencies are Broadcom SSB/BCMA/NVRAM/SPROM headers; integration role is to abstract the platform’s underlying on-chip bus choice for later init code. Risks/study notes: available enum/union members are config-gated, so build-time options directly change the visible API surface.
