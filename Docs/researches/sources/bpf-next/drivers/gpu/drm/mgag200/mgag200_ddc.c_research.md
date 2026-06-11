# Research: sources/bpf-next/drivers/gpu/drm/mgag200/mgag200_ddc.c

Source group: `group-001708-087b062aec4f`
Grouped report: `Docs/researches/groups/group-001708-087b062aec4f_research.md`

## `sources/bpf-next/drivers/gpu/drm/mgag200/mgag200_ddc.c`
Purpose: creates a bit-banged I2C DDC bus over MGA DAC GPIO pins. Important symbols: `struct mgag200_ddc`, GPIO helpers, `i2c_algo_bit_data` callbacks, lock-aware `pre_xfer/post_xfer`, release action, and `mgag200_ddc_create()`. Dependencies/integration: consumes `mdev->info->i2c` pin assignments, protects MMIO through `mdev->rmmio_lock`, and supplies the adapter to VGA connector init. Risks/study notes: the GPIO polarity is inverted by design; correctness depends on the device-info pin table and on the lock to serialize DDC reads against concurrent modesets.
