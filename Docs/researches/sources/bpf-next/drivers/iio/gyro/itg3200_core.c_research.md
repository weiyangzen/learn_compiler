# Research: sources/bpf-next/drivers/iio/gyro/itg3200_core.c

Source group: `group-001945-c3f2f35007cc`
Grouped report: `Docs/researches/groups/group-001945-c3f2f35007cc_research.md`

## `sources/bpf-next/drivers/iio/gyro/itg3200_core.c`
Purpose: core ITG3200 I2C driver with raw access, sample-rate control, optional trigger/buffer, mount matrix, and basic suspend/resume.
Important symbols: SMBus/I2C helper functions, `itg3200_initial_setup()` reset/device-ID/full-scale setup, channel layout for temp + XYZ, and sample frequency computed from DLPF mode plus divider.
Dependencies/integration: depends on `linux/iio/gyro/itg3200.h` for register constants/state, optional IRQ path delegated to `itg3200_buffer.c`.
Risks/study notes: TODO comment explicitly says low-pass filter control and PM are incomplete; available scan mask is `0xffffffff`, broader than the defined channel count; raw register reads happen without direct-mode claims, so buffer concurrency relies on simpler driver discipline.
