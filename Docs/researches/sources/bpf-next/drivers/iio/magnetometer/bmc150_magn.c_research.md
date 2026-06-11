# Research: sources/bpf-next/drivers/iio/magnetometer/bmc150_magn.c

Source group: `group-001957-693a5d6d5ddf`
Grouped report: `Docs/researches/groups/group-001957-693a5d6d5ddf_research.md`

## `sources/bpf-next/drivers/iio/magnetometer/bmc150_magn.c`
- Purpose: shared Bosch BMC150/BMC156/BMM150 magnetometer core implementing compensation, oversampling/ODR control, triggered buffers, optional DRDY trigger, PM, and regulator handling.
- Important symbols/config: trim register struct and compensation formulas, presets/ODR tables, `bmc150_magn_read_xyz()`, `set_max_odr()` guard between oversampling and ODR, exported `regmap_config`, `probe/remove`, PM ops. Dependencies/integration: consumed by I2C/SPI frontends via exported namespace `IIO_BMC150_MAGN`; uses mount matrix, IIO ext info, runtime/system PM, trigger registration. Risks/study notes: compensation depends on trim register reads on each sample path; trigger and direct-read paths both rely on mutex serialization and PM state correctness.
