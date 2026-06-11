# Research: sources/bpf-next/net/atm/atm_sysfs.c

Source group: `group-004025-3a2e0dc39bef`
Grouped report: `Docs/researches/groups/group-004025-3a2e0dc39bef_research.md`

## `sources/bpf-next/net/atm/atm_sysfs.c`
Purpose: sysfs/class integration for ATM devices.

Important symbols/configuration:
- Exposes device attributes:
  - `type`
  - `address` (ESI/MAC-like bytes)
  - `atmaddress` (formatted ATM local addresses)
  - `atmindex`
  - `carrier`
  - `link_rate`
- Defines ATM device class `atm_class` and uevent naming `NAME=%s%d`.
- Lifecycle helpers:
  - `atm_register_sysfs`
  - `atm_unregister_sysfs`
  - `atm_sysfs_init`
  - `atm_sysfs_exit`

Dependencies/integration:
- Operates on `struct atm_dev` and its `class_dev`.
- Uses address lists maintained by `addr.c`.

Risks:
- `atm_unregister_sysfs` only calls `device_del`; final free is deferred to device release callback, so callers must respect lifetime rules.
- `atmaddress_show` formats multiple addresses into a single buffer without pagination; bounded by `PAGE_SIZE`.

Study notes:
- Good reference for the kernel’s sysfs exposure of ATM-specific identity and link state.
