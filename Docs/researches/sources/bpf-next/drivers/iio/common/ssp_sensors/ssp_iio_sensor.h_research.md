# Research: sources/bpf-next/drivers/iio/common/ssp_sensors/ssp_iio_sensor.h

Source group: `group-001941-2d735b915b71`
Grouped report: `Docs/researches/groups/group-001941-2d735b915b71_research.md`

## `sources/bpf-next/drivers/iio/common/ssp_sensors/ssp_iio_sensor.h`
Purpose: shared SSP IIO sensor header with channel macros, conversion helpers, and common function declarations. Important symbols: `SSP_CHANNEL_AG()` standardizes 16-bit little-endian accel/gyro channels; `SSP_CHAN_TIMESTAMP()` defines the mixed timestamp channel; `ssp_convert_to_freq()` and `ssp_convert_to_time()` convert between ms delays and IIO sampling-frequency representations. Dependencies: IIO channel metadata macros and `div64_u64()` for 64-bit time/frequency math. Integration role: keeps user-visible channel layout and delay/frequency conversions consistent across SSP client drivers. Risks: conversion uses integer arithmetic with truncation, so round-trip frequency/time conversion is approximate for non-divisible values. Study notes: `SSP_FACTOR_WITH_MS` encodes `1e9` scaled-by-ms logic, which explains the integer/fractional split returned to IIO sysfs.
