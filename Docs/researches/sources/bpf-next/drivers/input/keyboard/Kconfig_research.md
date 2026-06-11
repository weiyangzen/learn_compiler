# Research: sources/bpf-next/drivers/input/keyboard/Kconfig

Source group: `group-002017-656efd325c30`
Grouped report: `Docs/researches/groups/group-002017-656efd325c30_research.md`

## `sources/bpf-next/drivers/input/keyboard/Kconfig`
- Purpose: Kconfig menu for input keyboard drivers.
- Important symbols/configuration: `menuconfig INPUT_KEYBOARD` gates the menu; each visible driver gets a `config KEYBOARD_*` symbol with dependency/select rules and module name help text.
- Dependencies/integration: visible subset includes `KEYBOARD_ADC`, `KEYBOARD_ADP5520`, `KEYBOARD_ADP5585`, `KEYBOARD_ADP5588`, and `KEYBOARD_AMIGA`, each matching source files in this work item. Several entries pull in shared helpers such as `INPUT_MATRIXKMAP`, `GPIOLIB`, `REGMAP_I2C`, and `SERIO`.
- Risks: Kconfig symbol names must stay aligned with the Makefile object mappings and each driver’s actual dependencies; subtle `select` use can broaden build reach.
- Study notes: for this subset, this file is the source of truth for build-time enablement and required subsystem dependencies, not runtime behavior.
