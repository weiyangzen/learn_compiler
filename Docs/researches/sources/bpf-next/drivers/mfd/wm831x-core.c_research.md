# Research: sources/bpf-next/drivers/mfd/wm831x-core.c

Source group: `group-002298-5c39d5f5ee8e`
Grouped report: `Docs/researches/groups/group-002298-5c39d5f5ee8e_research.md`

## `sources/bpf-next/drivers/mfd/wm831x-core.c`
- Purpose: WM831x core MFD layer. It defines register access policy, serialized regmap helpers, silicon identification, feature flags by variant/revision, child-device resource tables, suspend/shutdown hooks, and device initialization.
- Important symbols/config: `wm831x_isinkv_values[]` exports current-sink step values; `wm831x_reg_lock()/unlock()` manipulate the security key and `wm831x->locked`; `wm831x_regmap_config` defines 16-bit reg/value accesses with maple cache; `wm831x_device_init()` probes IDs/revision, seeds capability flags, applies pdata callbacks/default GPIO config, initializes IRQ/AUXADC/OTP, and instantiates MFD cells.
- Dependencies/integration: central dependency point for bus drivers (`wm831x-i2c.c`, `wm831x-spi.c`) and subfunctions (`irq`, `auxadc`, `otp`, regulators, RTC, GPIO, touch, power, watchdog). Child resources are wired with `mfd_add_devices()`.
- Risks: lock/unlock comments are internally inconsistent with implementation; many pdata-driven writes and some optional child adds ignore errors; device tables are duplicated per variant, so maintenance drift is easy; touch child creation return values are not checked; runtime behavior depends heavily on correctly reported `wm831x->type` and hardware IDs.
- Study notes: the key architectural split is bus-specific regmap setup outside this file, then `wm831x_device_init()` doing all common silicon detection and child enumeration.
