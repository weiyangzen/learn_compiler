# Research: sources/bpf-next/drivers/iio/imu/inv_icm42600/inv_icm42600_core.c

Source group: `group-001948-d09da5f5fedc`
Grouped report: `Docs/researches/groups/group-001948-d09da5f5fedc_research.md`

## `sources/bpf-next/drivers/iio/imu/inv_icm42600/inv_icm42600_core.c`
- Purpose: common device core for ICM-426xx variants, handling regmap setup policy, chip identification/reset, shared config writes, IRQ processing, FIFO dispatch, regulator/power management, and creation of separate gyro/accel IIO devices.
- Important symbols: `inv_icm42600_regmap_config` and `inv_icm42600_spi_regmap_config` define banked regmap access and SPI single-write constraints; `inv_icm42600_hw[]` maps whoami values to chip names and default configs; `inv_icm42600_set_{accel,gyro,temp}_conf()` and `inv_icm42600_set_pwr_mgmt0()` are the central configuration/power helpers.
- Dependencies/integration: uses regulators `vdd` and `vddio`, mount matrix properties, shared FIFO helpers, unseen gyro/temp/bus units, and installs IRQ handlers that timestamp in the hard IRQ and do FIFO/event work in the thread. `inv_icm42600_core_probe()` is the transport-facing entrypoint and exports PM ops for bus drivers.
- Risks/study notes: runtime/system PM is nontrivial because accel WoM/APEX can keep wake capability alive while the rest of the chip sleeps. The split between hard IRQ timestamp capture and threaded FIFO parse is deliberate and should be preserved if behavior is modified.
