# Research: sources/bpf-next/drivers/misc/lis3lv02d/lis3lv02d.c

Source group: `group-002305-c381ad6b654a`
Grouped report: `Docs/researches/groups/group-002305-c381ad6b654a_research.md`

## `sources/bpf-next/drivers/misc/lis3lv02d/lis3lv02d.c`
- Purpose: shared core for several ST accelerometers, covering chip identification, data conversion, sysfs, misc free-fall interface, input joystick support, IRQ handling, self-test, and power management helpers.
- Important symbols:
  - Global singleton device: `struct lis3lv02d lis3_dev`.
  - Data-path helpers: `lis3lv02d_get_xyz()`, `lis3lv02d_get_axis()`, chip-specific `read_data` implementations.
  - Power/context: `lis3lv02d_poweron()`, `lis3lv02d_poweroff()`, `lis3_context_save/restore()`.
  - Input/misc interfaces: `lis3lv02d_joystick_enable()`, `lis3lv02d_misc_*`.
  - Setup: `lis3lv02d_init_device()`, DT parser `lis3lv02d_init_dt()`, self-test `lis3lv02d_selftest()`.
- Dependencies/integration:
  - Bus frontends must fill function pointers (`read`, `write`, `blkread`, `init`, `reg_ctrl`) and set IRQ/platform data.
  - Uses faux devices for sysfs exposure, input subsystem for joystick, miscdevice for `/dev/freefall`, and optional runtime PM.
- Risks:
  - Global `lis3_dev` means the core is effectively singleton-oriented; multiple instances are awkward or unsafe.
  - Behavior varies significantly by `whoami`; correctness depends on picking the right register semantics, scale, and ODR masks.
  - IRQ and self-test handling for 8-bit variants is complex and platform-data driven.
- Study notes:
  - Read this as a chip-family framework with runtime-selected per-variant tables instead of separate drivers.
  - Three public faces exist: sysfs faux device, input joystick, and free-fall misc device.
