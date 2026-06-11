# Research: sources/bpf-next/include/linux/mfd/mt6332/registers.h

Source group: `group-003777-ce305b348a80`
Grouped report: `Docs/researches/groups/group-003777-ce305b348a80_research.md`

## `sources/bpf-next/include/linux/mfd/mt6332/registers.h`
- Purpose: exhaustive MT6332 register map for charger, boost, flash, core control, interrupts, BIF, power rails, AUXADC, startup, FGADC, OTP, LDO, IWLED, speaker, and debug blocks.
- Important symbols: top-level IDs/status/interrupt/dew registers around `0x8000+`, then banked regulator blocks around `0x8400+`, AUXADC around `0x8800+`, and startup/FGADC/OTP/LDO blocks around `0x8c00+`.
- Dependencies/integration: pure offset header for regmap-backed MFD children and core driver code.
- Risks: address space is nontrivial and segmented; downstream code must respect subsystem base regions and not confuse similarly named `CON` registers across domains.
- Study notes: BIF and IWLED blocks stand out as chip-specific functional areas worth locating in corresponding drivers when tracing battery ID or backlight support.
