# Research: sources/bpf-next/drivers/video/backlight/lcd.c

Source group: `group-003475-2c011be703dd`
Grouped report: `Docs/researches/groups/group-003475-2c011be703dd_research.md`

## `sources/bpf-next/drivers/video/backlight/lcd.c`
Core LCD class implementation, not a hardware driver: it registers the `lcd` device class, sysfs attributes, managed/unmanaged registration APIs, and global notification fanout. Key symbols are `lcd_device_register()`, `devm_lcd_device_register()`, `lcd_notify_blank_all()`, `lcd_notify_mode_change_all()`, and sysfs handlers for `lcd_power`, `contrast`, and `max_contrast`. Dependencies are the generic device model, `struct lcd_ops`, a global device list protected by `lcd_dev_list_mutex`, and the new kernel `guard(mutex)` cleanup helpers. Risks/study notes: sysfs setters ignore underlying callback return values and report success on write if the callback exists, and global notifications depend on drivers implementing `controls_device()` correctly.
