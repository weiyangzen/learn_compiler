# Research: sources/bpf-next/include/linux/mfd/da9063/registers.h

Source group: `group-003775-13f360cf1a6a`
Grouped report: `Docs/researches/groups/group-003775-13f360cf1a6a_research.md`

## `sources/bpf-next/include/linux/mfd/da9063/registers.h`
Purpose: exhaustive DA9063 PMIC register/bitfield map for MFD, regulator, GPIO, ADC, RTC, sequencer, LED/PWM, OTP, and variant handling. Important symbols: page-selection constants (`DA9063_REG_PAGE_CON`, page masks/modes), large address map split across functional blocks, and per-register bit macros such as IRQ/event masks, GPIO mux/type bits, buck/LDO control bits, ADC mux/result masks, RTC/alarm masks, and config/variant fields. Dependencies/integration: standalone macro header intended for regmap/I2C/SPI-access drivers; AD/BB-prefixed aliases show silicon/package variants sharing overlapping addresses. Risks/study notes: multiple variant-specific aliases map the same offsets, so callers must select the correct namespace; some comments/labels are easy to misread (`DA9063_REG_VIB` comment against `SUPPLIES`, `MON_REG_5/6` comments vs addresses), and the header mixes raw masks with encoded values, so driver code must avoid double-shifting.
