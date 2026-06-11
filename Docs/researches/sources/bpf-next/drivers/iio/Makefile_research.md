# Research: sources/bpf-next/drivers/iio/Makefile

Source group: `group-001920-852054231ca8`
Grouped report: `Docs/researches/groups/group-001920-852054231ca8_research.md`

## `sources/bpf-next/drivers/iio/Makefile`
- Purpose: build wiring for the IIO core and all IIO subdirectories.
- Important symbols/configuration: `industrialio.o` is composed from `industrialio-core.o`, `industrialio-event.o`, `inkern.o`, plus optional `industrialio-buffer.o`, `industrialio-trigger.o`, and `industrialio-acpi.o`; standalone modules include `industrialio-configfs.o`, `industrialio-gts-helper.o`, `industrialio-sw-device.o`, `industrialio-sw-trigger.o`, `industrialio-triggered-event.o`, `industrialio-backend.o`.
- Dependencies/integration: `CONFIG_IIO` builds the core; feature configs from Kconfig append source objects; `obj-y += <subdir>/` always descends into per-sensor-class directories, with actual file selection left to nested makefiles/configs.
- Risks/study notes: this is the authoritative map from Kconfig symbols to core objects; directory descent is unconditional, so per-subdir Kconfig/Makefile consistency matters.
