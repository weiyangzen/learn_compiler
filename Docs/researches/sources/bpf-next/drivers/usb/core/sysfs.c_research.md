# Research: sources/bpf-next/drivers/usb/core/sysfs.c

Source group: `group-003405-8fc9e7817a94`
Grouped report: `Docs/researches/groups/group-003405-8fc9e7817a94_research.md`

## `sources/bpf-next/drivers/usb/core/sysfs.c`
- Purpose: exposes USB device and interface state to sysfs, including descriptors, strings, configuration control, authorization, power management, and binary descriptor dumps.
- Important symbols: device attrs like `bConfigurationValue`, `authorized`, `remove`, `quirks`, `persist`, `autosuspend`, `usb2_hardware_lpm`, `usb3_hardware_lpm_u1/u2`; binary attrs `descriptors` and `bos_descriptors`; interface attrs like `modalias`, `supports_autosuspend`, interface `authorized`, `wireless_status`; setup helpers `usb_create_sysfs_dev_files()` / `usb_remove_sysfs_dev_files()` and `usb_create_sysfs_intf_files()` / `usb_remove_sysfs_intf_files()`.
- Dependencies: usbcore locking helpers, runtime PM, sysfs group merge/unmerge APIs, `usb_cache_string()`, quirk flags, OF node exposure, and root-hub-specific HCD authorization defaults.
- Integration role: this is the primary user-visible control/inspection surface for usbcore policy and descriptor data; it also connects interface authorization and wireless-status updates back into device model events.
- Risks: several writable attrs directly change live policy/state (`bConfigurationValue`, `authorized`, `remove`, `persist`, LPM settings); some reads/writes break sysfs active protection specifically to avoid unregister deadlocks; visibility of some attrs depends on cached strings or BOS presence.
- Study notes: string/interface attrs are lazily exposed only when backing data exists. Binary `descriptors` concatenates device descriptor first, then raw config descriptors.
