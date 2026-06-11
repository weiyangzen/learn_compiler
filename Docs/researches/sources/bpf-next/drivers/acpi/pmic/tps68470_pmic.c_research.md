# Research: sources/bpf-next/drivers/acpi/pmic/tps68470_pmic.c

Source group: `group-001034-dc48b737b2ed`
Grouped report: `Docs/researches/groups/group-001034-dc48b737b2ed_research.md`

## `sources/bpf-next/drivers/acpi/pmic/tps68470_pmic.c`
Purpose: ACPI opregion driver for TI TPS68470 PMIC, exposing power, regulator-value, clock, and clock-frequency address spaces.

Important symbols/configuration:
- Custom table type `struct tps68470_pmic_table` maps opregion slots to regmap registers and masks.
- Four opregion IDs: power `0xB0`, VR value `0xB1`, clock `0xB2`, clock freq `0xB3`.
- `tps68470_pmic_common_handler()` centralizes address lookup, access validation, locking, and read/write dispatch.

Dependencies/integration:
- Depends on TPS68470 MFD reg definitions from `<linux/mfd/tps68470.h>`.
- Builtin platform driver `tps68470_pmic_opregion`.
- Installs handlers directly rather than using `intel_pmic.c`.

Risks:
- Address decoding assumes offsets are contiguous 4-byte slots into each table.
- Power write validation is special-cased to allow `0`, `1`, or `3`, reflecting `S_IO_I2C_EN`; other handlers only check `value <= bitmask`.
- On install failure it destroys handlers but manually destroys the mutex only on the final error path.

Study notes:
- This driver is structurally parallel to the Intel PMIC opregion family but is fully standalone.
- The power, voltage, clock, and frequency tables represent distinct AML address spaces rather than one mixed namespace.
