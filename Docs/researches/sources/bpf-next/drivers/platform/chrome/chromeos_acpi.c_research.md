# Research: sources/bpf-next/drivers/platform/chrome/chromeos_acpi.c

Source group: `group-003070-6250ee339a04`
Grouped report: `Docs/researches/groups/group-003070-6250ee339a04_research.md`

## `sources/bpf-next/drivers/platform/chrome/chromeos_acpi.c`
ChromeOS ACPI sysfs exporter: it evaluates ACPI methods such as `BINF`, `CHSW`, `FWID`, `VBNV`, and nested `GPIO.*` packages, then exposes their values as read-only sysfs files. Important symbols are the `DEV_ATTR`/`GPIO_ATTR_GROUP` macros, `chromeos_acpi_evaluate_method()`, `chromeos_acpi_handle_package()`, and `get_gpio_pkg_num()`. It depends on ACPI object decoding and sysfs attribute groups; integration is a platform driver matched on `GGL0001`/`GOOG0016`. Risks/study notes: `chromeos_acpi_gpio_groups` is a file-global device count, so multiple matched devices would share visibility state; buffer/package rendering is defensive but only supports integer/string/buffer ACPI element types.
