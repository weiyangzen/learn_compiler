# Research: sources/bpf-next/drivers/mfd/wm8994-core.c

Source group: `group-002299-bba1fd6a6af9`
Grouped report: `Docs/researches/groups/group-002299-bba1fd6a6af9_research.md`

## `sources/bpf-next/drivers/mfd/wm8994-core.c`
- Purpose: I2C-backed MFD core for WM1811/WM8994/WM8958 audio codecs. It identifies the chip, acquires regulators, selects the right regmap/cache model, applies revision patches, initializes IRQs, and registers child devices for codec, GPIO, and on-chip LDOs.
- Important symbols: `wm8994_device_init()/wm8994_device_exit()` drive lifetime; `wm8994_suspend()/wm8994_resume()` implement runtime PM around regulator bulk enable/disable plus regcache mode changes; `wm8994_regulator_devs` and `wm8994_devs` describe MFD children; `wm8994_*_main_supplies[]` define per-variant power rails; `wm8994_*_patch[]` carry revision-specific register fixes.
- Dependencies/configuration: relies on `regmap`, `regulator_bulk_*`, `mfd_add_devices`, runtime PM, OF parsing, and helper APIs from `wm8994.h` plus public WM8994 register/type headers. DT properties parsed here include `wlf,gpio-cfg`, `wlf,micbias-cfg`, lineout mode flags, `wlf,spkmode-pu`, `wlf,csnaddr-pd`.
- Integration role: this is the hub that turns a raw I2C device into a multi-function device tree with power, IRQ, and register-cache state ready for subdrivers. `wm8994_i2c_probe()` only allocates state, creates a base regmap, and then defers to `wm8994_device_init()`.
- Risks: OF parsing appears suspicious: `wlf,ldoena-always-driven` is ORed into `pdata->lineout2fb` instead of `pdata->ldo_ena_always_driven`, while later suspend logic uses `ldo_ena_always_driven`; that property may be ignored. There are `BUG()` paths on unexpected device type. Reset writes reuse `wm8994_reg_read()` inline without explicit read-error handling. Child regulators are intentionally non-devres-managed because parent/child teardown ordering matters.
- Study notes: the init sequence is “bootstrap LDO child devices -> get/enable main supplies -> read ID/revision -> swap in variant regmap/cache -> hard reset -> apply patch -> GPIO/pull/LDO config -> IRQ init -> register functional children”. Suspend is cache-centric: sync selected wake-relevant registers, switch cache-only on, then drop supplies.
