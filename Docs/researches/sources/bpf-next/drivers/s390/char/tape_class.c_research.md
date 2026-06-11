# Research: sources/bpf-next/drivers/s390/char/tape_class.c

Source group: `group-003155-d530593f24c0`
Grouped report: `Docs/researches/groups/group-003155-d530593f24c0_research.md`

## `sources/bpf-next/drivers/s390/char/tape_class.c`
- Purpose: helper layer to create/remove tape class devices, their cdevs, and sysfs links.
- Important symbols/config: `register_tape_dev()` allocates `struct tape_class_device`, adds a `cdev`, creates the class device, and links it back to the physical device; `unregister_tape_dev()` reverses that.
- Dependencies/integration/risks/study notes: integrates `tapechar_*` with generic driver core/class/cdev APIs; sanitizes `/` to `!` in names before sysfs exposure; failure unwinding is explicit and worth checking if modifying registration order.
