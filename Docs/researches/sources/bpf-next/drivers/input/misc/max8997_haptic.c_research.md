# Research: sources/bpf-next/drivers/input/misc/max8997_haptic.c

Source group: `group-002023-ad2c623c066b`
Grouped report: `Docs/researches/groups/group-002023-ad2c623c066b_research.md`

## `sources/bpf-next/drivers/input/misc/max8997_haptic.c`
- Purpose: Haptic/rumble driver for MAX8997 using either internal pattern generation or external PWM mode, exposed through the FF memless input API.
- Important symbols/config: `struct max8997_haptic`, internal pattern register programming in `max8997_haptic_configure()`, regulator/PWM resource handling, and rumble strength mapped to a percentage-like `level`.
- Dependencies: MAX8997 MFD private/public headers, direct register write helpers (`max8997_write_reg`), PWM, regulator, workqueues, memless FF input framework, platform data (`max8997_haptic_platform_data`).
- Integration role: `probe()` consumes platform data from the parent MFD, chooses internal vs external mode, acquires regulator/PWM as needed, sets up FF input, and registers the device. Effects schedule work; close/removal disable haptics and free resources.
- Risks: Strong dependence on legacy platform data and synchronous register writes with ignored return values inside configuration helpers. External-mode PWM is started only after regulator/config writes due to historical ordering assumptions. Removal uses manual resource management rather than devm, so error paths matter.
- Study notes: The driver is split by mode: internal mode programs predefined pattern banks; external mode treats rumble level as PWM duty. The workqueue is the serialization point for effect changes.
