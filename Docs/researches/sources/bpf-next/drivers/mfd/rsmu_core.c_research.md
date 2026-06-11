# Research: sources/bpf-next/drivers/mfd/rsmu_core.c

Source group: `group-002294-219981960cd5`
Grouped report: `Docs/researches/groups/group-002294-219981960cd5_research.md`

## `sources/bpf-next/drivers/mfd/rsmu_core.c`
- Purpose: Transport-independent MFD core for Renesas SMU devices.
- Important symbols/config:
  - `rsmu_cm_devs`, `rsmu_sabre_devs`, `rsmu_sl_devs` define child device names for different chip families.
  - `rsmu_core_init()` selects the child set from `rsmu->type`, initializes `rsmu->lock`, and registers two children: PHC and clock-device.
- Dependencies/integration:
  - Called by both I2C and SPI frontends after regmap setup.
  - Child device names (`8a3400x-*`, `82p33x1x-*`, `8v19n85x-*`) are the integration contract with consumer drivers.
- Risks:
  - No extra teardown except `mutex_destroy()` in `rsmu_core_exit()`, so transport drivers own all bus/regmap lifetime.
- Study notes: This file is a simple type-to-children mapper; all bus complexity lives in `rsmu_i2c.c` and `rsmu_spi.c`.
