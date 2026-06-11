# Research: sources/bpf-next/drivers/acpi/platform_profile.c

Source group: `group-001034-dc48b737b2ed`
Grouped report: `Docs/researches/groups/group-001034-dc48b737b2ed_research.md`

## `sources/bpf-next/drivers/acpi/platform_profile.c`
Purpose: Implements the ACPI/global platform-profile sysfs interface and per-handler class devices for selecting power/performance profiles.

Important symbols/configuration:
- `struct platform_profile_handler` stores visible/hidden choice bitmaps, driver ops, class device, and minor.
- Profile names are fixed by `profile_names[]` and aligned to `enum platform_profile_option`.
- Global synchronization is `profile_lock`; instances are identified via `platform_profile_ida`.
- Exports registration/removal/notify/cycle APIs.

Dependencies/integration:
- Depends on `struct platform_profile_ops` callbacks: mandatory `probe`, `profile_get`, `profile_set`; optional `hidden_choices`.
- Creates a class `platform-profile` plus legacy attributes under `acpi_kobj`: `platform_profile` and `platform_profile_choices`.
- Uses modern cleanup helpers like `guard(mutex)` and `scoped_cond_guard`.

Risks:
- Aggregate legacy interface only allows setting profiles common to all registered handlers; mixed handler capabilities collapse to intersection semantics.
- Hidden choices are excluded from aggregate output except special single-handler handling.
- `platform_profile_cycle()` intentionally skips `custom` and `max-power`, so cycling does not enumerate the full enum space.
- Registration failure after `device_register()` requires careful rollback; this code does it, but ordering matters.

Study notes:
- Per-handler sysfs exposes `name`, `choices`, `profile`; legacy ACPI-level sysfs exposes merged state.
- `platform_profile_notify()` triggers both per-device uevent/sysfs notify and legacy global notify.
- Visibility of the legacy group is dynamic: no registered handlers means attributes are hidden.
