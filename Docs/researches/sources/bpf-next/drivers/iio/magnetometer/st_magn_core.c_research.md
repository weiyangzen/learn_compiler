# Research: sources/bpf-next/drivers/iio/magnetometer/st_magn_core.c

Source group: `group-001958-4dcff0620bef`
Grouped report: `Docs/researches/groups/group-001958-4dcff0620bef_research.md`

## `sources/bpf-next/drivers/iio/magnetometer/st_magn_core.c`
- Purpose/integration: common ST magnetometer core shared by I2C and SPI frontends. It defines channel layouts, the per-chip register/ODR/fullscale tables, raw read/write handlers, trigger wiring, and the common probe path.
- Key symbols/config: `st_magn_sensors_settings[]` is the heart of the driver, mapping WAI IDs and device names to register layouts, endian/layout variants (`st_magn_16bit_channels`, `_2_`, `_3_`, `_4_`), ODR tables, full-scale gain tables, BDU/DRDY/SPI-sim settings, and boot times. `st_magn_read_raw()` delegates raw access to `st_sensors_read_info_raw()` and reports scale from `current_fullscale`, including separate `gain2` for Z on older parts.
- Risks/study notes: this file is data-driven; most new-device work is table maintenance, not logic. The main risk is mismatching a chip to the wrong channel layout or endianness variant, which would silently corrupt axis data; mount-matrix handling is also centralized here.
