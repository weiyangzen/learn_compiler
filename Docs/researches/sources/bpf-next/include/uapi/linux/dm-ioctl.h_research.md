# Research: sources/bpf-next/include/uapi/linux/dm-ioctl.h

Source group: `group-003869-f5816dcce4f5`
Grouped report: `Docs/researches/groups/group-003869-f5816dcce4f5_research.md`

## `sources/bpf-next/include/uapi/linux/dm-ioctl.h`
- UAPI for device-mapper control ioctls: `struct dm_ioctl` is the fixed header for all requests, followed by variable payloads like `dm_target_spec`, `dm_target_deps`, `dm_name_list`, `dm_target_versions`, and `dm_target_msg`; command numbers and `_IOWR` encodings cover lifecycle, suspend/resume, table load/status, target messaging, geometry, polling, and multipath probing.
- Key ABI points are offset-based traversal (`data_start`, `next`), fixed name/UUID sizes, and flag-heavy behavior (`DM_QUERY_INACTIVE_TABLE_FLAG`, `DM_DEFERRED_REMOVE`, `DM_SECURE_DATA_FLAG`, etc.); study how active/inactive tables and event cookies share `event_nr`, and note the explicit warning that enum command ordering must match kernel-side `lookup_ioctl()`.
