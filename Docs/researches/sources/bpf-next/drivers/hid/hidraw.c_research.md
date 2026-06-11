# Research: sources/bpf-next/drivers/hid/hidraw.c

Source group: `group-001868-b3919bb501b0`
Grouped report: `Docs/researches/groups/group-001868-b3919bb501b0_research.md`

## `sources/bpf-next/drivers/hid/hidraw.c`
- Purpose: Character-device implementation exposing raw HID report traffic and raw-request ioctls to user space, without semantic parsing.
- Important symbols: Global device registry (`hidraw_major`, `hidraw_cdev`, `hidraw_table[]`, `minors_rwsem`); per-open state in `struct hidraw_list`; core file ops `hidraw_read/write/poll/open/release/ioctl`; exported transport hooks `hidraw_report_event()`, `hidraw_connect()`, and `hidraw_disconnect()`.
- Dependencies: VFS/char-device infrastructure, HID core raw request/output APIs, wait queues, fasync, rwsem/list/spinlock synchronization, and UAPI definitions from `<linux/hidraw.h>`.
- Integration role: Generic subsystem bridge between HID drivers and userspace tools. Individual HID transports call `hidraw_connect()`/`disconnect()` and feed inbound reports via `hidraw_report_event()`.
- Concurrency/lifecycle: `minors_rwsem` protects device table and open/existence refcount transitions; `list_lock` protects per-device reader lists; each open file has its own ring buffer and `read_mutex`. `hidraw_revoke()` marks only one open instance revoked via `HIDIOCREVOKE`.
- Risks: Buffer overflow policy is drop-on-full per reader, with no backpressure except missed events. Open/release paths rely on `hidraw_table[minor]` remaining valid while refs exist. IOCTL path multiplexes fixed-size and variable-size commands carefully, so future additions must preserve the `_IOC_*` validation rules.
- Study notes: This is infrastructure, not a device quirk. The best mental model is “raw access endpoint with per-fd queues plus direct GET/SET_REPORT plumbing.”
