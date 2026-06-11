# Research: sources/bpf-next/drivers/iio/gyro/mpu3050-core.c

Source group: `group-001945-c3f2f35007cc`
Grouped report: `Docs/researches/groups/group-001945-c3f2f35007cc_research.md`

## `sources/bpf-next/drivers/iio/gyro/mpu3050-core.c`
Purpose: full-featured core for MPU-3050 gyroscope with regulators, runtime PM, configurable full-scale/sample rate, optional hardware IRQ trigger with FIFO handling, buffered capture, calibration bias, and exposed I2C passthrough implications.
Important symbols: large register/bit definitions; `mpu3050_start_sampling()` programs PLL, calibration, DLPF/full-scale, and sample divider; `read_raw` powers up, temporarily forces 8 kHz sampling for instantaneous reads, then restores settings; `mpu3050_trigger_handler()` handles both direct register capture and FIFO draining with footer management when using the device’s own IRQ; `mpu3050_hw_init()` reads OTP memory and feeds it to the entropy pool.
Dependencies/integration: regmap transport, regulators `vdd`/`vlogic`, IIO triggered buffer and optional custom trigger, runtime PM, mount matrix, and device properties for IRQ polarity/open-drain.
Risks/study notes: trigger enable path uses `pm_runtime_get_sync()` without obvious error handling rollback; FIFO logic is subtle and timestamp semantics intentionally degrade to `0` once draining no longer matches the interrupt edge; direct raw reads reconfigure sample engine, which can perturb concurrent expectations if used while buffered paths are active.
