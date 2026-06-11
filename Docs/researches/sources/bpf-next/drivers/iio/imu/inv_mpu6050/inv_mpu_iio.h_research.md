# Research: sources/bpf-next/drivers/iio/imu/inv_mpu6050/inv_mpu_iio.h

Source group: `group-001949-26f166870b9f`
Grouped report: `Docs/researches/groups/group-001949-26f166870b9f_research.md`

## `sources/bpf-next/drivers/iio/imu/inv_mpu6050/inv_mpu_iio.h`
Main internal header for the legacy family. It defines register maps, chip enums, cached config/state structures, scan indices, constants/macros for power/FIFO/interrupt behavior, and the exported APIs that stitch core, ring, trigger, aux, and transport files together; watch the dense bitfield-based `chip_config` and the mixture of legacy platform-data orientation with newer `iio_mount_matrix`.
