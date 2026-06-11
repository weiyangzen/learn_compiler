# Research: sources/bpf-next/drivers/media/tuners/tuner-simple.c

Source group: `group-002242-3a369d061dd8`
Grouped report: `Docs/researches/groups/group-002242-3a369d061dd8_research.md`

## `sources/bpf-next/drivers/media/tuners/tuner-simple.c`
- Purpose: generic driver for older “4 control byte” tuners supporting analog TV, radio, and some digital tuning through static tuner-type tables.
- Important symbols: `struct tuner_simple_priv`; status helpers (`tuner_read_status`, `tuner_signal`, `tuner_stereo`, `tuner_islocked`); config selection path `simple_tuner_params()` -> `simple_config_lookup()` -> `simple_set_tv_freq()` / `simple_set_radio_freq()` / `simple_dvb_configure()`; hybrid instance sharing in `simple_tuner_attach()`.
- Dependencies: `tuner-simple.h`, `tuner-i2c.h`, `media/tuner-types.h`, V4L2 tuner/standard APIs, `tuners[]` database from `tuner-types.c`.
- Integration role: central adapter between `dvb_frontend` ops and the static tuner capability database; supports direct I2C tuning and “calc_regs only” mode when `i2c_adap == NULL`.
- Risks: many hardware-specific branches and magic constants make regression risk high; behavior depends heavily on external `tuners[]` metadata and insmod arrays `atv_input[]`/`dtv_input[]`; some status logic is device-family-specific and not uniform.
- Study notes: start with `simple_tuner_attach()` and the three tuning paths; most complexity is table-driven plus a few special-case chips like TDA9887-assisted tuners and dual-input Philips devices.
