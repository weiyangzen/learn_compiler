# Research: sources/bpf-next/drivers/iio/accel/kxsd9.h

Source group: `group-001923-8d450b9bb34c`
Grouped report: `Docs/researches/groups/group-001923-8d450b9bb34c_research.md`

## `sources/bpf-next/drivers/iio/accel/kxsd9.h`
Purpose: shared KXSD9 core interface between transport wrappers and the core driver.

- Declares `kxsd9_common_probe()`, `kxsd9_common_remove()`, and exported PM ops `kxsd9_dev_pm_ops`.
- Defines `KXSD9_STATE_RX_SIZE` and `KXSD9_STATE_TX_SIZE`, though this subset does not show active use.
- Dependencies: `<linux/device.h>`, `<linux/kernel.h>`, plus `struct regmap` usage via the probe prototype.
- Integration role: ABI boundary for SPI/I2C-style frontends and namespace-import users.
- Study note: tiny header; most protocol/register knowledge is intentionally kept in `kxsd9.c`.
