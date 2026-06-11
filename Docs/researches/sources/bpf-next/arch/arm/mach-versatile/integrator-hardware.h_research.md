# Research: sources/bpf-next/arch/arm/mach-versatile/integrator-hardware.h

Source group: `group-000712-e45e75d07c43`
Grouped report: `Docs/researches/groups/group-000712-e45e75d07c43_research.md`

## `sources/bpf-next/arch/arm/mach-versatile/integrator-hardware.h`
- Purpose: exhaustive Integrator platform memory map and register constant header.
- Important symbols: `IO_ADDRESS()` translation, boot ROM/SSRAM/SDRAM/logic-module bases, header/system/EBI register blocks, interrupt offsets, timer/UART/MMC/GPIO bases, and board-specific control bits.
- Dependencies/integration: central hardware contract for Integrator AP/CP support.
- Risks/study notes: very broad, legacy-style header with hard-coded physical layout; much of the rest of the Integrator code depends on these exact constants.
