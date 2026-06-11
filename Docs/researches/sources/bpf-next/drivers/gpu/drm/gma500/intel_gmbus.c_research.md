# Research: sources/bpf-next/drivers/gpu/drm/gma500/intel_gmbus.c

Source group: `group-001642-fedce81a4984`
Grouped report: `Docs/researches/groups/group-001642-fedce81a4984_research.md`

## `sources/bpf-next/drivers/gpu/drm/gma500/intel_gmbus.c`
- Purpose: implements Intel GMBUS/I2C transport for gma500, with both hardware GMBUS (`gmbus_xfer`) and GPIO bit-banged fallback (`intel_i2c_quirk_xfer`, `intel_gpio_create`); `gma_intel_setup_gmbus()` allocates one adapter per port and `gma_intel_teardown_gmbus()` unregisters them.
- Key symbols/config: `_wait_for`/`wait_for` poll MMIO status; `GMBUS_REG_READ/WRITE` indirect through `dev_priv->gmbus_reg`; `intel_gmbus.reg0` stores port + speed (`GMBUS_RATE_100KHZ` default, changed by `gma_intel_gmbus_set_speed()`); fallback GPIO pin mapping is hardcoded in `map_pin_to_reg`.
- Dependencies/integration/risks: depends on Linux I2C core, DRM logging, and register/macros from `psb_drv.h`/`psb_intel_reg.h`; Oaktrail/Poulsbo setup calls this during chip init. Notable risks: setup currently force-creates `force_bit` for every bus (`XXX force bit banging until GMBUS is fully debugged`), so hardware GMBUS is effectively bypassed from the start; timeout fallback allocates adapters lazily and error cleanup must match ownership exactly.
