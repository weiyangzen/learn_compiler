# Research: sources/bpf-next/drivers/platform/x86/msi-laptop.c

Source group: `group-003090-eee103824d27`
Grouped report: `Docs/researches/groups/group-003090-eee103824d27_research.md`

## `sources/bpf-next/drivers/platform/x86/msi-laptop.c`
- Purpose: Legacy MSI laptop support driver for EC-controlled backlight, radio toggles, sysfs platform features, RFKill integration, and hotkey interception via i8042.
- Important symbols: EC command constants, old/new EC masks, `struct quirk_entry`, backlight ops, many sysfs attributes, rfkill helpers, `msi_laptop_i8042_filter()`, DMI-based quirk selection.
- Dependencies/integration: Uses EC access, backlight, platform device/sysfs, rfkill, sparse-keymap input, i8042 keyboard filtering, ACPI video, and PM resume hooks.
- Behavior details: Behavior splits heavily by quirk flags: old EC models get vendor backlight and auto-brightness control, SCM models disable firmware Fn handling and synthesize RFKill/touchpad updates from keyboard-controller scan sequences. Wireless state may be read-only on some systems.
- Risks: Global mutable state and heavy quirking make control flow hard to reason about. Writes to EC bits are optimistic and minimally validated. Delayed work exists specifically because EC state may lag Fn-key hardware actions.
- Study notes: This file is a good example of a pre-WMI vendor driver that layers user-visible Linux interfaces over fragile EC and keyboard-controller contracts.
