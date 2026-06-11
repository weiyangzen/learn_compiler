# Research: sources/bpf-next/drivers/acpi/Makefile

Source group: `group-001018-965f294a31f0`
Grouped report: `Docs/researches/groups/group-001018-965f294a31f0_research.md`

## `sources/bpf-next/drivers/acpi/Makefile`
- Purpose: build wiring for the ACPI core and drivers.
- Important symbols/configuration: `ccflags-$(CONFIG_ACPI_DEBUG) += -DACPI_DEBUG_OUTPUT`, custom DSDT dependency on `tables.o`, monolithic `acpi-y` core composition, and many `obj-$(CONFIG_...)` selectors for optional drivers/subdirs.
- Dependencies/integration: mirrors `Kconfig`; `acpi.o` aggregates core sources while selected leaf drivers build as separate modules or built-in objects. `processor.o`, `fan.o`, and `video.o` are multi-object modules with their own `*-objs` lists.
- Risks/study notes: `CONFIG_ACPI_CUSTOM_DSDT_FILE` affects `tables.o` build inputs directly. This file is the quickest map from config symbol to source object.
