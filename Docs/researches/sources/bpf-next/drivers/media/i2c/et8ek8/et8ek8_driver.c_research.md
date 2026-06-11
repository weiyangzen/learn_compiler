# Research: sources/bpf-next/drivers/media/i2c/et8ek8/et8ek8_driver.c

Source group: `group-002134-4fdcad8c0ab4`
Grouped report: `Docs/researches/groups/group-002134-4fdcad8c0ab4_research.md`

## `sources/bpf-next/drivers/media/i2c/et8ek8/et8ek8_driver.c`
- Purpose: full V4L2 sensor driver for the Toshiba ET8EK8 5 MP camera sensor, including power sequencing, register-list-based mode programming, gain/exposure/test-pattern controls, frame format/interval negotiation, and OTP/private-memory dumping.
- Important symbols: `struct et8ek8_sensor` stores current format, power refs, controls, current mode reglist, and a cached 128-byte `priv_mem`; the driver relies heavily on external register-list data/types from `et8ek8_reg.h`, especially `meta_reglist`, `struct et8ek8_reglist`, and mode descriptors.
- Register programming model: raw I2C helpers support 8/16-bit accesses plus buffered multi-message writes. `et8ek8_i2c_write_regs()` interprets register sequences with terminators and delay markers, and `et8ek8_reglist_find_mode_fmt()` / `et8ek8_reglist_find_mode_ival()` select the closest supported mode from imported tables.
- Controls and streaming: `V4L2_CID_GAIN` maps through a static analog/digital gain table; `V4L2_CID_EXPOSURE` writes a 16-bit exposure register; `V4L2_CID_TEST_PATTERN` programs multiple test-pattern registers; `et8ek8_configure()` pushes the selected reglist then reapplies cached controls before `et8ek8_stream_on()`.
- Format/frame-interval API: the single source pad enumerates bus codes, sizes, and intervals from the imported reglists. Active-state format changes update `current_reglist` and recompute control ranges such as exposure max and pixel rate.
- Power and lifecycle: power is reference-counted with `power_count` under `power_lock`; `registered()` creates a sysfs `priv_mem` file, initializes hardware, imports/validates reglists, reads EEPROM/OTP into cache, and only then initializes controls. Open/close toggle power through the old-style subdev power API.
- Dependencies: clocks, reset GPIO, regulator, V4L2 subdev/media entity/control APIs, I2C core, and especially the unseen `et8ek8_reg.h`/`et8ek8_mode.o` data definitions.
- Risks: strong dependence on unseen register-list data correctness; uses legacy patterns like `.s_power`, `registered()`, and a sysfs binary-ish attribute for private memory; power sequencing comments explicitly note reset polarity is misinterpreted and should not be copied; OTP reads rely on magic register protocol and delays.
- Study notes: this file is best understood as “table-driven sensor core.” The algorithmic logic is mainly reglist selection, control translation, and power/reference management; actual sensor mode details live in the external mode tables not shown here.
