# Research: sources/bpf-next/include/linux/mfd/rohm-bd71828.h

Source group: `group-003779-47a9ac0cff72`
Grouped report: `Docs/researches/groups/group-003779-47a9ac0cff72_research.md`

## `sources/bpf-next/include/linux/mfd/rohm-bd71828.h`
- Purpose: shared register and interrupt definitions for the ROHM BD71828 PMIC.
- Important symbols/configuration: regulator IDs and voltage-table sizes, run/idle/suspend/LPSR enable masks, DVS control-selection masks for BUCK1/2/6/7, per-regulator control register addresses, GPIO/32k/RTC/charger/battery/LED register blocks, grouped main IRQ masks (`BD71828_INT_*_MASK`) plus detailed per-source IRQ enums and bit masks.
- Dependencies/integration: depends on `bits.h` and ROHM shared/generic MFD headers; child drivers use this header together with the shared ROHM infrastructure to implement regulators, RTC, LEDs, charger, fuel-gauge, and GPIO features.
- Risks/study notes: like other PMIC MFD headers, this is a dense raw-register ABI; correct use depends on pairing the right interrupt group register with the right bit definitions and respecting which rails support DVS vs fixed-voltage behavior. Study main IRQ grouping first, then the regulator mode/DVS controls, then the battery/charger measurement registers.
