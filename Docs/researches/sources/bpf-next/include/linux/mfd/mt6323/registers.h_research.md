# Research: sources/bpf-next/include/linux/mfd/mt6323/registers.h

Source group: `group-003777-ce305b348a80`
Grouped report: `Docs/researches/groups/group-003777-ce305b348a80_research.md`

## `sources/bpf-next/include/linux/mfd/mt6323/registers.h`
- Purpose: exhaustive hardware register address map for the MediaTek MT6323 PMIC.
- Important symbols: thousands of literal register offsets grouped by subsystem: charger, startup, speaker, top clock/reset, interrupt control/status, SPI/dew security, bucks/LDOs, efuse, RTC mix, audio, AUXADC, and accessory detect.
- Dependencies/integration: no includes; intended as the canonical source for regmap field definitions and subsystem drivers.
- Risks: raw defines only, no grouping types or comments beyond section names; consumers must avoid copy/paste mistakes across very similar register families.
- Study notes: naming is systematic. `_SET`/`_CLR` companion registers imply write-1-to-set/clear programming patterns, which is important when reading core driver code.
