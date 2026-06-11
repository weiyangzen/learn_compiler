# Research: sources/bpf-next/drivers/iio/chemical/bme680_core.c

Source group: `group-001939-103f541f4324`
Grouped report: `Docs/researches/groups/group-001939-103f541f4324_research.md`

## `sources/bpf-next/drivers/iio/chemical/bme680_core.c`
Transport-agnostic BME680 core implementing calibration parsing, compensation math for temperature/pressure/humidity/gas, heater configuration, direct reads, triggered-buffer reads, and runtime PM. Important symbols are `struct bme680_calib`, `struct bme680_data`, compensation helpers copied from Bosch API, oversampling configuration, gas heater setup, and triggered-buffer handler that bulk-reads 15 bytes into a packed scan struct. Integration role is the substantive sensor logic reused by both I2C and SPI wrappers; risks are the mathematical complexity, strict forced-mode timing assumptions in `bme680_wait_for_eoc()`, and subtle calibration reload behavior when `par_t2` is zero.
