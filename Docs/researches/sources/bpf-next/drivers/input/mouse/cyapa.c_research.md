# Research: sources/bpf-next/drivers/input/mouse/cyapa.c

Source group: `group-002025-f01c4201f527`
Grouped report: `Docs/researches/groups/group-002025-f01c4201f527_research.md`

## `sources/bpf-next/drivers/input/mouse/cyapa.c`
- Purpose: Core Cypress APA I2C/SMBus trackpad driver handling generation detection (Gen3/5/6), power management, IRQ-driven event delivery, firmware update, calibration/baseline sysfs, and input-device creation.
- Important symbols/configuration: Bus helpers `cyapa_i2c_read/write()`; state detection pipeline `cyapa_get_state()`, `cyapa_poll_state()`, `cyapa_check_is_operational()`, `cyapa_detect()`; lifecycle functions `cyapa_initialize()` and `cyapa_reinitialize()`; runtime/system PM hooks; sysfs attributes `firmware_version`, `product_id`, `update_fw`, `baseline`, `calibrate`, `mode`, plus power tuning attributes. Behavior is delegated through `cyapa->ops` to generation-specific implementations from other compilation units.
- Dependencies: I2C/SMBus, regulator control, runtime PM, IRQ threading, firmware loader, ACPI/OF matching, MT input APIs, and generation ops declared in `cyapa.h` and implemented in `cyapa_gen3/5/6.c`.
- Integration role: This file is the common policy/orchestration layer for the composite `cyapatp` object from the Makefile. It owns device detection, chooses the right `cyapa_dev_ops`, creates the input device only when the hardware is operational, and keeps the device bound even in bootloader mode so sysfs recovery and firmware update remain possible.
- Risks: Concurrency is nontrivial: command IRQs, touch IRQs, firmware update, PM transitions, and reinitialization all serialize through `state_sync_lock` and per-generation command state. Error recovery can recreate the input device or power-cycle the device, so lifetime assumptions must be checked carefully.
- Study notes: Read this as a framework file, not the full protocol implementation. The key is to separate common lifecycle/PM/sysfs logic here from generation-specific wire protocol and report parsing in the other `cyapa_gen*.c` files that are referenced but not shown.
