# Research: sources/bpf-next/drivers/base/firmware_loader/Makefile

Source group: `group-001054-89e09c621558`
Grouped report: `Docs/researches/groups/group-001054-89e09c621558_research.md`

## `sources/bpf-next/drivers/base/firmware_loader/Makefile`
- Purpose: build wiring for the firmware loader.
- Important symbols: `obj-$(CONFIG_FW_LOADER) += firmware_class.o`; optional object aggregation for `fallback.o`, `fallback_platform.o`, `sysfs.o`, `sysfs_upload.o`; separate `fallback_table.o` when user-helper is enabled.
- Dependencies: feature configs map directly to compilation units; `obj-y += builtin/` always descends into built-in firmware support directory.
- Integration role: determines the final composition of `firmware_class` and related helpers.
- Risks / study notes: `fallback_table.o` is not part of `firmware_class-objs`; it is built separately, which matters for symbol visibility and init ordering assumptions.
