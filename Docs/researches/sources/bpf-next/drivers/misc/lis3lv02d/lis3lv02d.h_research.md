# Research: sources/bpf-next/drivers/misc/lis3lv02d/lis3lv02d.h

Source group: `group-002305-c381ad6b654a`
Grouped report: `Docs/researches/groups/group-002305-c381ad6b654a_research.md`

## `sources/bpf-next/drivers/misc/lis3lv02d/lis3lv02d.h`
- Purpose: internal header for the LIS3LV02D family core and bus glue.
- Important symbols:
  - Register enums for common, 8-bit, 12-bit, 3DC, and 331DLH variants.
  - Bitfield enums for control/status/wakeup/click configuration.
  - Device identity enums `WAI_*` and type enums.
  - Main core struct `struct lis3lv02d` with bus ops, caches, PM/input/misc state, IRQ config, platform data, and DT node.
  - Exported core API: `lis3lv02d_init_device()`, `lis3lv02d_poweron/off()`, `lis3lv02d_remove_fs()`, etc.
- Dependencies/integration:
  - Includes public platform-data definitions from `<linux/lis3lv02d.h>`.
  - Shared by both I2C and SPI transport files.
- Risks:
  - The struct mixes transport, PM, input, IRQ, and user-interface state, so lifecycle ordering is delicate.
  - Global `extern struct lis3lv02d lis3_dev` reinforces singleton assumptions.
- Study notes:
  - This file is the best map of chip capability differences and the core/bus contract.
