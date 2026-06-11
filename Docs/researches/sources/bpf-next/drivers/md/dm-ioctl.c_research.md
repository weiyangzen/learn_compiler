# Research: sources/bpf-next/drivers/md/dm-ioctl.c

Source group: `group-002079-073ab4711043`
Grouped report: `Docs/researches/groups/group-002079-073ab4711043_research.md`

## `sources/bpf-next/drivers/md/dm-ioctl.c`
- Purpose: implements the userspace control plane for device-mapper via the misc char device `/dev/mapper/control`, including device creation, table load/suspend/resume, listing, status, messages, and polling.
- Important symbols/configuration:
  - Device registry nodes: `struct hash_cell`, stored in `name_rb_tree` and `uuid_rb_tree`.
  - Ioctl dispatch table in `lookup_ioctl()`.
  - Core handlers: `dev_create`, `dev_remove`, `dev_rename`, `dev_suspend`, `table_load`, `table_clear`, `table_status`, `target_message`, `list_devices`, `list_versions`.
  - User-buffer handling: `check_version()`, `copy_params()`, `validate_params()`, `get_result_buffer()`.
- Dependencies:
  - DM core, DM IMA hooks, miscdevice, compat ioctls, rbtree, userspace copy helpers.
- Integration role:
  - Owns global device lookup by name/uuid/dev, inactive-table staging (`hc->new_map`), and event/poll exposure.
  - Bridges user ABI (`struct dm_ioctl`, `struct dm_target_spec`, etc.) to DM core objects (`mapped_device`, `dm_table`, `target_type`).
- Risks:
  - ABI parsing is security-sensitive; much of the file is bounds/alignment/string validation.
  - Locking is nontrivial: `_hash_lock` protects registries, `dm_hash_cells_mutex` protects mdptr/name/uuid access, SRCU protects live tables.
  - Resume path temporarily detaches `hc->new_map`; failure handling must reinsert or destroy it correctly.
- Study notes:
  - For lifecycle flow read: `dev_create()` -> `table_load()` -> `do_resume()` -> `dev_remove()`.
  - For ABI handling read: `ctl_ioctl()` -> `check_version()` -> `copy_params()` -> `lookup_ioctl()` -> handler -> `copy_to_user()`.
  - Hash lookup always prefers UUID over name over dev number.
