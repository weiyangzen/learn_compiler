# Research: sources/bpf-next/drivers/platform/x86/x86-android-tablets/acer.c

Source group: `group-003093-2f61ca75fb9e`
Grouped report: `Docs/researches/groups/group-003093-2f61ca75fb9e_research.md`

## `sources/bpf-next/drivers/platform/x86/x86-android-tablets/acer.c`
- Purpose/integration: Acer board-description file for specific Android-origin tablets. It contributes `x86_dev_info` instances that describe synthetic I2C devices, platform devices, GPIO properties, and optional init/exit hooks.
- Key symbols/deps: `acer_a1_840_info` describes charger, sensors, touchscreen, `intel-int3496`, and shared battery software nodes; `acer_a1_840_init()` finds `chtdc_ti_battery` and attaches a software node with battery properties; `acer_b1_750_info` describes a Novatek touchscreen and BMA250E accelerometer. Dependencies are the common x86 tablet core, GPIO software-node infrastructure, and shared battery metadata from `shared-psy-info.h`.
- Risks/study notes: the A1-840 cleanup intentionally leaks the software-node handle to avoid freeing strings still referenced by another driver, which is a pragmatic but important lifetime caveat. All board descriptions are tightly coupled to ACPI path strings, GPIO indexes, and IRQ routing.
