# Research: sources/bpf-next/drivers/platform/x86/quickstart.c

Source group: `group-003091-bcec58ed085f`
Grouped report: `Docs/researches/groups/group-003091-bcec58ed085f_research.md`

## `sources/bpf-next/drivers/platform/x86/quickstart.c`
- Purpose: ACPI Direct App Launch button driver for `PNP0C32` devices. It exposes a single generic key input plus a `button_id` sysfs attribute derived from firmware `GHID`.
- Important symbols/configuration: `quickstart_data` stores the GHID-derived `id` and input device; `quickstart_keymap[]` intentionally maps scancode `0x1` to `KEY_UNKNOWN`; `QUICKSTART_EVENT_RUNTIME` is the expected notify event.
- Dependencies/integration: depends on ACPI notify handlers, sparse-keymap input, wakeup initialization, and ACPI netlink event generation. The GHID evaluation also flushes pending wake-related notifications.
- Risks: all button semantics are delegated to userspace, so kernel behavior is intentionally generic; only GHID buffer lengths 1, 2, or 4 are accepted; unexpected ACPI notify values are logged as errors.
- Study notes: the file is small. The main design choice is exposing vendor-defined button identity to userspace instead of hardcoding per-model meanings.
