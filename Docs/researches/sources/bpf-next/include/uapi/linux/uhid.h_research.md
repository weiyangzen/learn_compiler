# Research: sources/bpf-next/include/uapi/linux/uhid.h

Source group: `group-003882-36b6e683c50c`
Grouped report: `Docs/researches/groups/group-003882-36b6e683c50c_research.md`

## `sources/bpf-next/include/uapi/linux/uhid.h`
Comprehensive userspace HID transport ABI for `/dev/uhid`. Important symbols are `enum uhid_event_type`, report/create/start request structs, `UHID_DATA_MAX`, compatibility legacy event/struct aliases, and the packed `struct uhid_event` tagged union that carries all traffic. It depends on `<linux/input.h>`, `<linux/types.h>`, and `<linux/hid.h>` and integrates with userspace emulated HID devices that exchange reports/events with the kernel HID subsystem. Risks: strict packed ABI, mixed legacy/current events, fixed-size large payload arrays, and the need to zero-extend short reads/writes as documented.
