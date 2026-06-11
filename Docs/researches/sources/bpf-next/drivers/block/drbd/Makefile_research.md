# Research: sources/bpf-next/drivers/block/drbd/Makefile

Source group: `group-001060-fb369c4716f1`
Grouped report: `Docs/researches/groups/group-001060-fb369c4716f1_research.md`

## `sources/bpf-next/drivers/block/drbd/Makefile`
- Purpose: Build manifest for the DRBD driver.
- Important symbols/config: `drbd-y` aggregates the core objects; `drbd-$(CONFIG_DEBUG_FS) += drbd_debugfs.o` conditionally adds debugfs support; `obj-$(CONFIG_BLK_DEV_DRBD) += drbd.o` builds the final composite module/object.
- Dependencies: `drbd_debugfs.o` is build-time gated by `CONFIG_DEBUG_FS`; the rest of the listed objects are always part of DRBD when enabled.
- Integration role: defines the link composition of the driver and shows that `drbd_actlog.c`, `drbd_bitmap.c`, `drbd_buildtag.c`, and debugfs are supporting pieces of a larger subsystem.
- Risks: none in logic here, but this file is the authoritative source for which implementation units are linked into DRBD.
- Study notes: useful for scoping research: not all DRBD behavior is in the provided files, and missing pieces like `drbd_main.o`, `drbd_req.o`, and `drbd_state.o` are central.
