# Research: sources/bpf-next/include/linux/mfd/mt6323/core.h

Source group: `group-003777-ce305b348a80`
Grouped report: `Docs/researches/groups/group-003777-ce305b348a80_research.md`

## `sources/bpf-next/include/linux/mfd/mt6323/core.h`
- Purpose: MT6323 core interrupt numbering for PMIC-wide IRQ status bits.
- Important symbols: `enum MT6323_IRQ_STATUS_numbers` with sparse numbering, especially the jump to `LDO = 16`.
- Dependencies/integration: no includes; meant to feed IRQ-domain or regmap-IRQ tables in MT6323 core drivers.
- Risks: sparse enum values mean code must not assume dense 0..N packing for register indexing without handling gaps.
- Study notes: the names expose the high-level interrupt classes: speaker, battery, watchdog, keys, thermal, charger/USB detect, RTC, and overcurrent rails.
