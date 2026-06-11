# Research: sources/bpf-next/drivers/iio/imu/inv_icm42600/inv_icm42600_temp.h

Source group: `group-001949-26f166870b9f`
Grouped report: `Docs/researches/groups/group-001949-26f166870b9f_research.md`

## `sources/bpf-next/drivers/iio/imu/inv_icm42600/inv_icm42600_temp.h`
Header-only temperature channel contract for the 42600 family. `INV_ICM42600_TEMP_CHAN()` standardizes the IIO temp channel descriptor and `inv_icm42600_temp_read_raw()` is the only exported helper; integration-wise this keeps temp wiring shared across sensor frontends, and the visible detail to retain is the 16-bit signed scan type without explicit endianness override here.
