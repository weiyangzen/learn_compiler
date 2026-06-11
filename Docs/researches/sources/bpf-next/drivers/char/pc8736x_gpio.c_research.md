# Research: sources/bpf-next/drivers/char/pc8736x_gpio.c

Source group: `group-001087-40325d1869c8`
Grouped report: `Docs/researches/groups/group-001087-40325d1869c8_research.md`

## `sources/bpf-next/drivers/char/pc8736x_gpio.c`
- Purpose: char driver for PC8736x GPIO pins, layered on `nsc_gpio` helpers.
- Important symbols: Super-I/O accessors `superio_inb/outb`, discovery `pc8736x_superio_present`, per-pin config `select_pin`, `pc8736x_gpio_configure[_fn]`, runtime GPIO ops `pc8736x_gpio_get/set/current/change`, `pc8736x_gpio_ops`.
- Dependencies/configuration: probes legacy Super-I/O config ports `0x2e/0x4e`, expects IDs `PC87365/PC87366`; allocates either fixed or dynamic major via module param `major`; uses `request_region` for GPIO I/O range and a `platform_device` only for logging/ownership context.
- Integration role: exports 32 minors, one per GPIO pin, through a single `cdev`; `open()` injects the ops table so generic `nsc_gpio_read/write` can act on the selected pin.
- Risks/study notes: several error paths ignore `cdev_add()` failure; hardware assumptions are BIOS-heavy (“device enabled”/“GPIO unit enabled” must already be true); shadow state is software-maintained and may drift from hardware if pins change externally.
