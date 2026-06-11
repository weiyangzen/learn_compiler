# Research: sources/bpf-next/drivers/staging/media/atomisp/i2c/atomisp-gc2235.c

Source group: `group-003318-d5c8a114359b`
Grouped report: `Docs/researches/groups/group-003318-d5c8a114359b_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/i2c/atomisp-gc2235.c`
- Purpose: AtomISP-specific V4L2 subdevice driver for the GalaxyCore GC2235 2MP raw sensor.
- Key symbols: low-level I2C helpers (`gc2235_read_reg`, `gc2235_write_reg`, `gc2235_write_reg_array`), exposure programming (`__gc2235_set_exposure`), platform-controlled power/clock/GPIO sequencing (`power_ctrl`, `gpio_ctrl`, `power_up`, `power_down`), format/stream/subdev ops, and probe/remove registration.
- Dependencies/integration: tightly coupled to unavailable `gc2235.h`, AtomISP platform glue (`atomisp_gmin_platform.h`, `gmin_camera_platform_data`, `atomisp_register_i2c_module`), V4L2 subdev/media entity/control APIs, ACPI matching, and platform callbacks for regulators, GPIOs, CSI setup, and clocks.
- Risks/study notes: this is not a generic upstream-style sensor driver; it relies on platform callbacks and global state like `is_init`; power sequencing and resolution programming use opaque tables from `gc2235.h`; there are inconsistencies in Bayer format reporting (`SGRBG10` vs `SBGGR10`) visible in different ops that merit attention during review.
