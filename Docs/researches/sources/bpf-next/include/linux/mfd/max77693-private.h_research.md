# Research: sources/bpf-next/include/linux/mfd/max77693-private.h

Source group: `group-003776-cc84102df85f`
Grouped report: `Docs/researches/groups/group-003776-cc84102df85f_research.md`

## `sources/bpf-next/include/linux/mfd/max77693-private.h`
- Purpose: internal register definitions and bitfields for MAX77693 PMIC/charger/flash/MUIC/haptic support.
- Important symbols: PMIC/charger/MUIC/haptic register enums, flashlight current/timer/boost constants, charger state enums, numerous charger/MUIC field masks, interrupt-source bit masks, and IRQ enumerations for PMIC and MUIC domains.
- Dependencies: `linux/i2c.h`; this header is mostly macro/enum data.
- Integration role: supplies the low-level ABI for multiple child drivers: flash LED, charger, MUIC switch, and haptic; the interrupt grouping macros (`SRC_IRQ_*`) map top-level interrupt fanout.
- Risks/study notes: heavy register sharing and multiple interrupt domains make namespace confusion easy; some comments expose unit conversions and defaults that likely drive user-visible limits, so verify implementation uses the same scales; typo-like names such as `CHGDETREUN` appear in enums/macros and must be matched exactly by code.
