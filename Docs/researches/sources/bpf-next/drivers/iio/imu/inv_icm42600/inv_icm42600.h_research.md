# Research: sources/bpf-next/drivers/iio/imu/inv_icm42600/inv_icm42600.h

Source group: `group-001948-d09da5f5fedc`
Grouped report: `Docs/researches/groups/group-001948-d09da5f5fedc_research.md`

## `sources/bpf-next/drivers/iio/imu/inv_icm42600/inv_icm42600.h`
- Purpose: central shared header for register definitions, enums, state structs, FIFO API, and cross-file declarations.
- Important symbols: `struct inv_icm42600_state` is the driver-wide object shared by gyro and accel IIO devices; enums define chip variants, modes, full-scale values, ODRs, and filters; register macros encode banked “virtual” addresses and bitfields for config, FIFO, interrupts, WoM/APEX, and offsets.
- Dependencies/integration: pulls in IIO, runtime PM, regulators, mount-matrix support, and `inv_sensors_timestamp`; function prototypes show the division of labor among core, accel, gyro, temp, and buffer units.
- Risks/study notes: this header is dense and is the best map of hardware/ABI surface. The banked register scheme and mixed endian rules are central to understanding why core regmap config and FIFO parsing look the way they do.
