# Research: sources/bpf-next/drivers/platform/chrome/chromeos_tbmc.c

Source group: `group-003070-6250ee339a04`
Grouped report: `Docs/researches/groups/group-003070-6250ee339a04_research.md`

## `sources/bpf-next/drivers/platform/chrome/chromeos_tbmc.c`
ChromeOS ACPI tablet-mode switch driver. It evaluates ACPI method `TBMC`, reports `SW_TABLET_MODE` through an input device, refreshes state on ACPI notify `0x80`, and marks the platform device as wake-capable. Key symbols are `chromeos_tbmc_query_switch()`, `chromeos_tbmc_notify()`, and the open/resume hooks. Dependencies are ACPI notifications, input switch reporting, and PM wakeup helpers. Study note: the driver is deliberately narrow; all real state authority stays in firmware.
