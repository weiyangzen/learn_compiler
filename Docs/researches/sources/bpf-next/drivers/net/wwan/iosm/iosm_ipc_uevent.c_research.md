# Research: sources/bpf-next/drivers/net/wwan/iosm/iosm_ipc_uevent.c

Source group: `group-002922-5c0d868df841`
Grouped report: `Docs/researches/groups/group-002922-5c0d868df841_research.md`

## `sources/bpf-next/drivers/net/wwan/iosm/iosm_ipc_uevent.c`
- Purpose: sends modem state notifications to userspace as asynchronous kernel uevents.
- Important symbols: `ipc_uevent_send()` allocates `struct ipc_uevent_info`, formats `IOSM_EVENT=<event>`, and schedules `ipc_uevent_work()`; worker emits `KOBJ_CHANGE` via `kobject_uevent_env()`.
- Dependencies/integration: uses generic kernel workqueues and the device’s `kobj`.
- Risks/study notes: allocation uses `GFP_ATOMIC`, so callers can invoke from atomic context; the event string must fit in `MAX_UEVENT_LEN`.
