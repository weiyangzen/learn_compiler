# Research: sources/bpf-next/drivers/iio/chemical/sgp40.c

Source group: `group-001940-c1dcdf4a7560`
Grouped report: `Docs/researches/groups/group-001940-c1dcdf4a7560_research.md`

## `sources/bpf-next/drivers/iio/chemical/sgp40.c`
I2C driver for Sensirion SGP40 that exposes raw resistance and a derived VOC index computed locally from a configurable sigmoid model. Key symbols are `sgp40_exp()` (fixed-point Taylor approximation), `sgp40_calc_voc()`, `sgp40_measure_resistance_raw()`, `sgp40_read_raw()/write_raw()`, and default compensation state in `sgp40_probe()`. Dependencies are CRC8, I2C, mutex protection for temperature/humidity/calibration state, and direct-mode IIO only. Study notes: VOC is intentionally approximate and device-vendor-algorithm-inspired rather than using the official full library; fixed-point stability, exponent overflow control, and user-provided temp/RH compensation are the main areas to scrutinize.
