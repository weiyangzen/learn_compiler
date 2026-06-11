# Research: sources/bpf-next/drivers/iio/imu/inv_icm45600/inv_icm45600_core.c

Source group: `group-001949-26f166870b9f`
Grouped report: `Docs/researches/groups/group-001949-26f166870b9f_research.md`

## `sources/bpf-next/drivers/iio/imu/inv_icm45600/inv_icm45600_core.c`
Main chip-management layer for ICM-456xx: custom virtual-reg regmap bus, chip tables/default configs, power/config setters, probe/setup, IRQ handling, runtime/system PM, and shared temperature reads. Important symbols are `inv_icm45600_{ireg_read,ireg_write}()`, `inv_icm45600_set_{accel,gyro}_conf()`, `inv_icm45600_core_probe()`, PM ops export, and per-chip `inv_icm45600_chip_info` objects; it integrates every transport with common register semantics and dual accel/gyro subdevices, with visible risks including proceeding after a valid-but-unexpected `WHOAMI`, using host timestamps while FIFO packets also carry timestamp fields, and subtle mode coercion based on ODR thresholds.
