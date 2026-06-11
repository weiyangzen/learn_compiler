# Research: sources/bpf-next/include/linux/mfd/max77705-private.h

Source group: `group-003776-cc84102df85f`
Grouped report: `Docs/researches/groups/group-003776-cc84102df85f_research.md`

## `sources/bpf-next/include/linux/mfd/max77705-private.h`
- Purpose: register and status definitions for MAX77705 PMIC/charger/fuel-gauge/RGB LED family support.
- Important symbols: top-level IRQ-source bits, PMIC version/revision masks, RGB blink timing constants, `enum max77705_hw_rev`, register enums for PMIC/charger/fuel gauge/LED blocks, and battery/charge state enums.
- Dependencies: relies on `BIT`/`GENMASK` macros but does not include `linux/bits.h` directly in the visible snippet, so inclusion order likely matters.
- Integration role: shared private ABI for drivers handling charger, fuel gauge, LED, and haptics-related PMIC control on MAX77705.
- Risks/study notes: the 2025 copyright update suggests recent maintenance; verify include dependencies because the header itself lacks explicit `bits.h`; LED delay constants encode piecewise timing tables rather than one linear formula.
