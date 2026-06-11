# Research: sources/bpf-next/drivers/hid/i2c-hid/Makefile

Source group: `group-001868-b3919bb501b0`
Grouped report: `Docs/researches/groups/group-001868-b3919bb501b0_research.md`

## `sources/bpf-next/drivers/hid/i2c-hid/Makefile`
- Purpose: Object composition and module wiring for HID-over-I2C.
- Important symbols/configuration: `obj-$(CONFIG_I2C_HID_CORE) += i2c-hid.o`; `i2c-hid-objs = i2c-hid-core.o`; `i2c-hid-$(CONFIG_DMI) += i2c-hid-dmi-quirks.o`; separate objects are built for ACPI/OF/vendor frontends.
- Dependencies: Mirrors Kconfig symbol structure; optional DMI quirks are folded into the shared `i2c-hid.o`.
- Integration role: Makes `i2c-hid.o` the reusable transport library and builds small platform glue modules (`i2c-hid-acpi.o`, etc.) against it.
- Risks: Link composition is split between the common object and per-platform frontends, so symbol visibility and init ordering depend on keeping shared code in `i2c-hid-core.o` rather than duplicating it.
- Study notes: Short but important for understanding that `i2c-hid-acpi.c` is not standalone; it is only a probe wrapper around the common core.
