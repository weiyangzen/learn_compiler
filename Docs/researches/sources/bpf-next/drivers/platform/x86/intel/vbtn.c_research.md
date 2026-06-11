# Research: sources/bpf-next/drivers/platform/x86/intel/vbtn.c

Source group: `group-003088-68fd7b375601`
Grouped report: `Docs/researches/groups/group-003088-68fd7b375601_research.md`

## `sources/bpf-next/drivers/platform/x86/intel/vbtn.c`
Purpose: ACPI platform driver for Intel “virtual button” devices on 2-in-1 systems, translating ACPI notifications into input key and switch events. Important symbols: button and switch sparse keymaps, `intel_vbtn_priv`, `detect_tablet_mode()` via ACPI `VGBS`, `notify_handler()`, DMI allowlist for switch reporting, and suspend hooks that suppress wake-trigger button events while still issuing wakeups. Dependencies/integration: matches ACPI HID `INT33D6`, uses `sparse-keymap`, ACPI notify handlers, DMI, input core, and `dual_accel_detect()` to suppress unreliable tablet-mode reporting on systems with dual accelerometers. Risks/study notes: switch input registration can be deferred until the first switch event, but is intentionally skipped on dual-accelerometer systems; dock events are mapped to `KE_IGNORE` because firmware abuses `SW_DOCK`; VGBS semantics are vendor-fragile and normalized by explicit flag handling.
