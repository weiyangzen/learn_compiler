# Research: sources/bpf-next/drivers/iio/imu/inv_mpu6050/inv_mpu_acpi.c

Source group: `group-001949-26f166870b9f`
Grouped report: `Docs/researches/groups/group-001949-26f166870b9f_research.md`

## `sources/bpf-next/drivers/iio/imu/inv_mpu6050/inv_mpu_acpi.c`
ACPI quirk/support layer used only on ACPI-enabled builds to create an auxiliary I2C client behind the sensor’s mux. Key logic is DMI matching for Asus T100, `CNF0` package parsing, fallback extraction of primary/secondary I2C addresses from ACPI resources, and `inv_mpu_acpi_create_mux_client()`; integration is with the mux created by the I2C transport, and the risk surface is high because board-specific AML/package assumptions and name-string rewriting are inherently fragile.
