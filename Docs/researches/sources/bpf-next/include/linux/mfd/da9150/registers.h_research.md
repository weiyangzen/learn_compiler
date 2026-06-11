# Research: sources/bpf-next/include/linux/mfd/da9150/registers.h

Source group: `group-003775-13f360cf1a6a`
Grouped report: `Docs/researches/groups/group-003775-13f360cf1a6a_research.md`

## `sources/bpf-next/include/linux/mfd/da9150/registers.h`
Purpose: DA9150 register map and bitfield catalog spanning charger, adapter detection, GPIO, GPADC, firmware/core microcontroller interface, Coulomb counter, auxiliary timer, and battery temperature logic. Important symbols: dense page-based register definitions (`DA9150_PAGE_CON_*`), event/mask/status banks, charger control/status fields, GPIO mode/config fields, ADET/VBUS/ID detection fields, firmware/core download controls, and measurement blocks (`CC_*`, `TBAT_*`, `GPADC_*`). Dependencies/integration: uses `<linux/bitops.h>` for `BIT()`, and is intended as the canonical ABI between MFD core and DA9150 functional subdrivers. Risks/study notes: the header redefines generic names like `DA9150_PAGE_SHIFT/MASK` multiple times for each page block; values are identical but repeated macros can obscure grep-based analysis. Many fields are encoded values, not plain masks, so code must pair `_SHIFT`/`_MASK` carefully when composing register writes.
