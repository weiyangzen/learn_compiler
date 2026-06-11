# Research: sources/bpf-next/arch/mips/include/asm/mach-ath79/ar71xx_regs.h

Source group: `group-000773-2d9c738f69f9`
Grouped report: `Docs/researches/groups/group-000773-2d9c738f69f9_research.md`

## `sources/bpf-next/arch/mips/include/asm/mach-ath79/ar71xx_regs.h`
Large register map for AR71xx/AR724x/AR913x/AR93xx/QCA95xx/QCA956x families. It defines peripheral base addresses, register offsets, bitfields, reset/PLL/GPIO/SPI/MII/GMAC/DDR/SRIF constants, revision IDs, hidden MAC config registers, and SoC-variant-specific capability knobs. Dependencies are only generic types/MMIO/bit ops, but integration-wise this header is the central symbolic map used by nearly every low-level ATH79 driver and board file. Risks/study notes: many names are variant-specific or reused across related SoCs, so correct SoC gating is essential when reading or programming registers.
