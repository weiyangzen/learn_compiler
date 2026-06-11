# Research: sources/bpf-next/include/linux/hidraw.h

Source group: `group-003761-805f7e474c15`
Grouped report: `Docs/researches/groups/group-003761-805f7e474c15_research.md`

## `sources/bpf-next/include/linux/hidraw.h`
- Purpose: kernel-side hidraw declarations for raw HID userspace access.
- Important symbols: `struct hidraw`, `struct hidraw_report`, `struct hidraw_list` ring buffer state, and init/connect/disconnect/report-event hooks with `CONFIG_HIDRAW` stubs.
- Dependencies/integration: includes `uapi/linux/hidraw.h`; used by HID core to push raw reports into per-open buffered readers with async notification support.
- Risks: fixed-size per-reader ring (`HIDRAW_BUFFER_SIZE`) implies overflow/drop behavior in implementation; revoked/open/exist states require careful synchronization across disconnect and read paths.
- Study notes: compared with hiddev, hidraw keeps transport payloads opaque and centers on buffering/report delivery rather than semantic field decoding.
