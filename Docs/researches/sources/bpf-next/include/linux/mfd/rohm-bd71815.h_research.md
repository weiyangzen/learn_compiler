# Research: sources/bpf-next/include/linux/mfd/rohm-bd71815.h

Source group: `group-003779-47a9ac0cff72`
Grouped report: `Docs/researches/groups/group-003779-47a9ac0cff72_research.md`

## `sources/bpf-next/include/linux/mfd/rohm-bd71815.h`
- Purpose: shared definitions for the ROHM BD71815 PMIC, spanning regulators, RTC, charger, battery monitor, coulomb counter, GPIO/GPO, and interrupt status.
- Important symbols/configuration: regulator IDs, a large register enum with functional gaps, numerous per-register masks for buck/LDO enable and mode control, RTC and battery/charger status bits, interrupt enable masks and detailed interrupt enums, and coulomb-counter helpers like `CCNTRST`, `CCNTENB`, and direction bits.
- Dependencies/integration: depends on `regmap`; this header is the common ABI for ROHM BD71815 MFD children such as regulator, RTC, charger, battery-monitor, and power-key logic.
- Risks/study notes: the register enum mixes domains densely, and there are visible duplicate macro names (`VBAT_MON_DET` / `VBAT_MON_RES`) plus placeholder entries like `BD71815_REG_IGNORE_0`, so readers should prefer the specific functional block they need rather than assuming the enum is a clean linear map. Pay attention to whether a mask refers to an enable register, a latched status register, or a measurement register.
