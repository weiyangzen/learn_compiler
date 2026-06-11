# Research: sources/bpf-next/drivers/platform/chrome/Kconfig

Source group: `group-003070-6250ee339a04`
Grouped report: `Docs/researches/groups/group-003070-6250ee339a04_research.md`

## `sources/bpf-next/drivers/platform/chrome/Kconfig`
ChromeOS platform Kconfig menu: it defines the umbrella `CHROME_PLATFORMS` option and a large set of EC/ACPI/platform features (`CROS_EC`, bus transports, lightbar, chardev, debugfs, sysfs, type-C, pstore, privacy screen, tablet switch, KUnit tests, etc.). Integration role is build orchestration across ChromeOS-specific subsystems. Study note: many feature drivers default to `MFD_CROS_EC_DEV`, so this file expresses a strong dependency tree around the EC MFD stack.
