# Research: sources/bpf-next/drivers/input/keyboard/Makefile

Source group: `group-002017-656efd325c30`
Grouped report: `Docs/researches/groups/group-002017-656efd325c30_research.md`

## `sources/bpf-next/drivers/input/keyboard/Makefile`
- Purpose: maps `CONFIG_KEYBOARD_*` symbols to object files for the keyboard subdirectory.
- Important symbols/configuration: visible entries bind `CONFIG_KEYBOARD_ADC` to `adc-keys.o`, `CONFIG_KEYBOARD_ADP5520` to `adp5520-keys.o`, `CONFIG_KEYBOARD_ADP5585` to `adp5585-keys.o`, `CONFIG_KEYBOARD_ADP5588` to `adp5588-keys.o`, and `CONFIG_KEYBOARD_AMIGA` to `amikbd.o`.
- Dependencies/integration: this is the build-system bridge from Kconfig to compilation.
- Risks: any rename or symbol drift between Kconfig, source filenames, and module aliases breaks builds or silently drops drivers from the build.
- Study notes: useful mostly for confirming the exact config symbol/object pairing of the visible keyboard drivers.
