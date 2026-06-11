# Research: sources/bpf-next/drivers/iio/light/rohm-bu27034.c

Source group: `group-001955-b0c4758ff2d3`
Grouped report: `Docs/researches/groups/group-001955-b0c4758ff2d3_research.md`

## `sources/bpf-next/drivers/iio/light/rohm-bu27034.c`
- Purpose: IIO driver for the ROHM BU27034 ambient light sensor, exposing one processed `IIO_LIGHT` channel (`mlux`) plus two raw 16-bit intensity channels; optional software-buffered capture is implemented because the chip has no data-ready interrupt.
- Important symbols/config: `struct bu27034_data`, `bu27034_gains[]`, `bu27034_itimes[]`, `bu27034_fixp_calc_lx()`, `bu27034_buffer_thread()`; regmap ranges explicitly mark data and status registers volatile/read-only; scale/time handling is delegated to the IIO GTS helper namespace.
- Dependencies/integration/risks: depends on `regmap`, `regulator`, `iio_gts`, `kfifo`; probe wires an I2C device with OF match `rohm,bu27034anuc`; notable risks are the polling-based buffer timing fragility called out in comments, direct-read error paths in `bu27034_get_mlux()` that can leave measurement enabled, and a suspicious `return 0` on gain-read failure inside `bu27034_try_set_int_time()`.
