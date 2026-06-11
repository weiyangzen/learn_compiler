# Research: sources/bpf-next/drivers/firmware/dmi-sysfs.c

Source group: `group-001294-dfd324843c2f`
Grouped report: `Docs/researches/groups/group-001294-dfd324843c2f_research.md`

## `sources/bpf-next/drivers/firmware/dmi-sysfs.c`
- Purpose: Exposes full DMI structures and selected decoded subfields through `/sys/firmware/dmi/...`, including raw binary access and special handling for System Event Log (type 15).
- Important symbols:
  - `struct dmi_sysfs_entry` is the per-DMI-record object storing a copied `dmi_header`, instance number, scan position, list linkage, and optional child kobject.
  - Generic entry support provides textual attrs (`length`, `handle`, `type`, `instance`, `position`) plus binary `raw` reads via `find_dmi_entry()` + `dmi_walk()`.
  - Specialized type-15 support defines `struct dmi_system_event_log`, decoded attrs via `DMI_SYSFS_SEL_FIELD`, and binary `raw_event_log` access through I/O ports or physical memory mapping depending on `access_method`.
  - `dmi_sysfs_register_handle()` is the setup callback that instantiates one kobject per DMI entry and attaches specializations/binfiles.
- Dependencies/configuration:
  - Requires `dmi_kobj` and DMI walking support from architecture code; initialized as a module with `module_init`/`module_exit`.
  - Admin-only access is enforced in sysfs show/read paths using `capable(CAP_SYS_ADMIN)` and `BIN_ATTR_ADMIN_RO(...)`.
  - Uses `CONFIG_HAS_IOPORT` conditionally for SEL raw access through port I/O; otherwise only physical-memory access is compiled.
- Integration role: This is the richer, low-level DMI exposure layer for tooling that needs raw SMBIOS structures or record-type-specific data, distinct from the simpler identity strings in `dmi-id.c`.
- Risks / edge cases:
  - Lookup is lazy: each read re-finds the record by `(type, instance)` through `dmi_walk()`, so the code must tolerate entry disappearance and returns `-EIO` in that case.
  - SEL raw access touches hardware-backed sources (`outb`/`inb`, `dmi_remap`); unsupported or unknown access methods degrade to `-EIO` with rate-limited logs.
  - Cleanup relies on kobject lifetime rules; the global `entry_list` plus spinlock exists mainly to coordinate teardown with lazy releases.
- Study notes:
  - `dmi_entry_length()` includes the formatted header plus trailing string area up to the double-NUL terminator; that definition governs raw binary reads and bounds checks.
  - Instance numbering is per DMI type (`instance_counts[type]`), while `position` is global scan order; both are surfaced in sysfs.
  - The code cleanly separates generic attrs from mapped/specialized attrs with two `sysfs_ops` tables, which is the key structural pattern in this file.
