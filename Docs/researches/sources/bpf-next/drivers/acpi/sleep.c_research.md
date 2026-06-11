# Research: sources/bpf-next/drivers/acpi/sleep.c

Source group: `group-001036-2f8062dbe2c5`
Grouped report: `Docs/researches/groups/group-001036-2f8062dbe2c5_research.md`

## `sources/bpf-next/drivers/acpi/sleep.c`
- Purpose: ACPI system sleep/hibernate/poweroff implementation, including suspend-to-RAM, s2idle, S4 hibernation, S5 shutdown, wake-device programming, and platform-specific DMI quirks.
- Important symbols/configuration: `sleep_states[]` caches supported S-states; `acpi_pm_start()/acpi_pm_end()` bracket transitions and hold `acpi_scan_lock`; `acpi_pm_prepare()/acpi_pm_finish()` manage wake devices, GPEs, EC transaction blocking, NVS save/restore, and waking vector; `acpi_suspend_ops`, `acpi_s2idle_ops`, and `acpi_hibernation_ops` register with generic PM; boot/runtime knobs include `acpi_no_s5`, `nvs_nosave`, `nvs_nosave_s3`, `old_suspend_ordering`, and `acpi_sleep_default_s3`.
- Dependencies/integration: tied to ACPICA sleep APIs, EC helpers, wakeup-device lists from scan code, generic suspend/hibernate/sys-off frameworks, syscore, reboot notifier, and DMI matching; exports `acpi_target_system_state()`.
- Risks/study notes: behavior diverges significantly by config (`CONFIG_ACPI_SLEEP`, `CONFIG_SUSPEND`, `CONFIG_HIBERNATION`, `CONFIG_PM_SLEEP`); many correctness paths depend on ordering around `_TTS`, `_PTS` (via `acpi_sleep_prepare()`), GPE disable/reenable, and EC blocking; s2idle wake validation is careful to distinguish real ACPI SCI wake sources from noise and rearm SCI when needed.
