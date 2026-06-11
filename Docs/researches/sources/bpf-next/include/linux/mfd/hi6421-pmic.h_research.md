# Research: sources/bpf-next/include/linux/mfd/hi6421-pmic.h

Source group: `group-003775-13f360cf1a6a`
Grouped report: `Docs/researches/groups/group-003775-13f360cf1a6a_research.md`

## `sources/bpf-next/include/linux/mfd/hi6421-pmic.h`
Purpose: minimal shared definitions for the Hi6421 PMIC driver. Important symbols: bus-address translation macro for 4-byte register stride, max register number, OCP/debounce control register address, debounce selection values, enable bits, `struct hi6421_pmic` carrying only a regmap, and `enum hi6421_type` for silicon variants. Dependencies/integration: intended for regulator/IRQ children that need the stride rule and OCP control constants. Risks/study notes: the small surface suggests most policy lives elsewhere; all register addresses are already bus-shifted, so double-application of `HI6421_REG_TO_BUS_ADDR()` would be a common mistake.
