# Research: sources/bpf-next/drivers/mfd/ucb1x00-assabet.c

Source group: `group-002297-196fcff7733e`
Grouped report: `Docs/researches/groups/group-002297-196fcff7733e_research.md`

## `sources/bpf-next/drivers/mfd/ucb1x00-assabet.c`
Purpose: Small machine-specific companion driver for UCB1x00 on Assabet. It exposes three ADC-backed sysfs attributes and registers a `gpio-keys` child for six GPIO-backed buttons.

Important symbols/configuration:
- `UCB1X00_ATTR()` macro generates read-only device attributes `vbatt`, `vcharger`, and `batt_temp`, each wrapping `ucb1x00_adc_enable()`, `ucb1x00_adc_read()`, and `ucb1x00_adc_disable()`.
- `ucb1x00_assabet_add()` fills six `gpio_keys_button` entries using `ucb->gpio.base + i`, polling every 50 ms.
- `ucb1x00_assabet_driver` plugs into the UCB1x00 core’s private driver registry via `ucb1x00_register_driver()`.

Dependencies and integration role:
- Depends on the UCB1x00 core APIs and gpiolib/input platform data APIs.
- It is not a standalone bus driver; it is a leaf client layered on the internal `ucb1x00_driver` registration mechanism from `ucb1x00-core.c`.

Risks:
- `platform_device_register_data()` result is stored in `dev->priv`, but errors are not checked before creating sysfs files.
- `device_create_file()` return values are ignored; partial sysfs setup failures are silent.
- Button GPIO numbering assumes `ucb->gpio.base` is valid and contiguous.

Study notes:
- This is an example of older board-specific MFD client code: direct sysfs attributes, static button tables, and no DT/ACPI discovery.
