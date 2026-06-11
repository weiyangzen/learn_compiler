# Research: sources/bpf-next/drivers/platform/x86/lenovo/wmi-gamezone.c

Source group: `group-003090-eee103824d27`
Grouped report: `Docs/researches/groups/group-003090-eee103824d27_research.md`

## `sources/bpf-next/drivers/platform/x86/lenovo/wmi-gamezone.c`
- Purpose: Implements Lenovo Legion “GameZone” WMI support as a `platform_profile` provider and thermal-mode event participant.
- Important symbols: `LENOVO_GAMEZONE_GUID`; WMI method IDs `SMARTFAN_SUP/SET/GET`; `struct lwmi_gz_priv`; `lwmi_gz_profile_get()/set()`; DMI quirk table for broken extreme-mode firmware.
- Dependencies/integration: Uses `lwmi_dev_evaluate_int()` from helpers, subscribes to `LENOVO_WMI_EVENTS`, and exposes a notifier to `LENOVO_WMI_OTHER` so that “Other Mode” can query current thermal mode.
- Behavior details: Maps firmware thermal modes to standard `platform_profile` values. `current_mode` is cached under a spinlock and updated both on direct set/get and on WMI event notifications.
- Risks: Firmware support is version- and DMI-dependent; `PLATFORM_PROFILE_MAX_POWER` is gated by both reported support version and blacklist quirks. Mode-setting assumes firmware accepts enum values directly.
- Study notes: This file is the policy bridge between Lenovo-specific thermal mode values and generic Linux platform profile semantics.
