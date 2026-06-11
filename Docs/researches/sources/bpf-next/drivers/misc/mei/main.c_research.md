# Research: sources/bpf-next/drivers/misc/mei/main.c

Source group: `group-002307-5e9e799bdfa9`
Grouped report: `Docs/researches/groups/group-002307-5e9e799bdfa9_research.md`

## `sources/bpf-next/drivers/misc/mei/main.c`
Purpose: character-device frontend and sysfs surface for MEI, including open/read/write/ioctl/poll/fsync/fasync, device registration, and class/module initialization.

Important symbols/configuration:
- File ops: `mei_open()`, `mei_release()`, `mei_read()`, `mei_write()`, `mei_ioctl()`, `mei_poll()`, `mei_fsync()`, `mei_fasync()`.
- Connection flows: `mei_ioctl_connect_client()`, `mei_ioctl_connect_vtag()`, `mei_vt_support_check()`.
- Notification ioctls: `IOCTL_MEI_NOTIFY_SET/GET` handled via helper functions.
- Sysfs attrs: `fw_status`, `hbm_ver`, `hbm_ver_drv`, `tx_queue_limit`, `fw_ver`, `dev_state`, `trc`, `kind`.
- Registration: `mei_register()`, `mei_deregister()`, `mei_init()`, `mei_exit()`.

Dependencies:
- Depends on client/core helpers for connection, read/write queueing, notification, and state changes.
- Uses `struct mei_device` produced by hardware drivers and exposes it as `/dev/mei*`.

Integration role:
- User/kernel boundary for MEI clients and operational observability.

Risks:
- Several operations sleep after dropping the device lock and revalidate connection state on resume; callers must tolerate `-ENODEV` after waits.
- VTAG reconnect logic can replace the current `mei_cl` with an existing one shared across file pointers.
- `tx_queue_limit` is runtime-tunable via sysfs and directly affects backpressure behavior.

Study notes:
- `mei_ioctl_connect_vtag()` is the most specialized path here; it implements shared MEI connections partitioned by virtual tags.
- `mei_set_devstate()` also triggers sysfs notification for `dev_state`.
