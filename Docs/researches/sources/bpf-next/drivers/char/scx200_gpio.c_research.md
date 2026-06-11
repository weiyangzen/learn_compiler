# Research: sources/bpf-next/drivers/char/scx200_gpio.c

Source group: `group-001087-40325d1869c8`
Grouped report: `Docs/researches/groups/group-001087-40325d1869c8_research.md`

## `sources/bpf-next/drivers/char/scx200_gpio.c`
- Purpose: SCx200 GPIO char driver using the shared `nsc_gpio` command/read helpers.
- Important symbols: exported `scx200_gpio_ops`; `scx200_gpio_open()` validates minor and injects ops via `file->private_data`; init path allocates major/minors and registers a single `cdev` for `MAX_PINS`.
- Dependencies/configuration: depends on hardware-specific functions from `<linux/scx200_gpio.h>` (`scx200_gpio_present`, `scx200_gpio_configure`, `scx200_gpio_get/set/change/current`); optional fixed major through module parameter.
- Integration role: thin glue layer that turns SCx200 GPIO primitives into a user-visible character-device range and also exports the ops table for other kernel users.
- Risks/study notes: minimal error handling around `cdev_add()` and no explicit cleanup of partial failures beyond platform/cdev registration; functionality and safety come mostly from the lower SCx200 helpers and shared `nsc_gpio` parser.
