# Research: sources/bpf-next/drivers/iio/accel/bmc150-accel-i2c.c

Source group: `group-001922-57509eda8274`
Grouped report: `Docs/researches/groups/group-001922-57509eda8274_research.md`

## `sources/bpf-next/drivers/iio/accel/bmc150-accel-i2c.c`
I2C transport wrapper for the BMC150 core, plus ACPI-only logic for unusual dual-accelerometer 2-in-1 platforms. Key pieces are `bmc150_accel_probe/remove`, ACPI match tables, standard I2C/OF IDs, and the DUAL250E/BOSC0200 helpers that may instantiate a second ACPI-described I2C client and issue a DSM call to re-enable keyboard/touchpad after resume. It depends on the core exports from `bmc150-accel.h`, I2C regmap init, ACPI DSM APIs, delayed work, and ACPI secondary-device instantiation. Integration role: chooses `block_supported` based on adapter functionality, creates the `regmap`, passes optional name/type overrides into `bmc150_accel_core_probe()`, and cleans up the extra ACPI-created client on remove. Risks/study notes: the BOSC0200 ACPI HID intentionally overlaps unrelated BMI323 systems and relies on chip-ID rejection in core probe; the DSM call intentionally triggers an ACPI type-mismatch warning; and the dual-device path only runs for ACPI-enumerated devices without a normal I2C ID.
