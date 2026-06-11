# Research: sources/bpf-next/drivers/acpi/x86/utils.c

Source group: `group-001037-43761e4993bf`
Grouped report: `Docs/researches/groups/group-001037-43761e4993bf_research.md`

## `sources/bpf-next/drivers/acpi/x86/utils.c`
Purpose: Collection of x86 ACPI quirks: `_STA` overrides, storage D3 heuristics, Android-tablet I2C/serdev/battery quirks, Dell UART special handling, and an `mwait` CPU-idle blacklist.

Important symbols/configuration: `override_status_ids[]` is a CPU/DMI-scoped table that forces ACPI device status present or absent by HID/UID or absolute ACPI path. `acpi_device_override_status()` is the consumer. `force_storage_d3()` enables a Low Power S0 + Zen heuristic for NVMe D3. `acpi_quirk_skip_dmi_ids[]` stores DMI quirk bitmasks controlling I2C, UART, AC/battery, and GPIO event behavior. Exported helpers include `acpi_quirk_skip_i2c_client_enumeration()`, `acpi_quirk_skip_gpio_event_handlers()`, `acpi_quirk_skip_serdev_enumeration()`, and `acpi_quirk_skip_acpi_ac_and_battery()`. `acpi_proc_quirk_mwait_check()` applies a DMI-based `IDLE_NOMWAIT`.

Dependencies: ACPI HID/UID/path matching, DMI, x86 CPU feature/model matching, platform-device creation for Dell UART backlight, optional `CONFIG_X86_ANDROID_TABLETS`, and FADT Low Power S0 flag.

Integration role: Cross-cutting policy layer used by ACPI enumeration and subsystem-specific code to ignore bogus firmware descriptions or prefer native drivers.

Risks: Quirk bits combine multiple behaviors, so DMI matching mistakes have broad effects. `acpi_quirk_skip_serdev_enumeration()` has side effects: matching `DELL0501` also registers a static `dell-uart-backlight` platform device. Status overrides by absolute ACPI path are fragile against firmware renames.

Study notes: The Android-tablet path intentionally skips many ACPI-described peripherals because the real hardware is instantiated elsewhere; “skip” here often means “ignore broken firmware description,” not absence of hardware.
