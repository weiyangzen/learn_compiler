# Research: sources/bpf-next/drivers/usb/mon/usb_mon.h

Source group: `group-003445-66b9937aaa37`
Grouped report: `Docs/researches/groups/group-003445-66b9937aaa37_research.md`

## `sources/bpf-next/drivers/usb/mon/usb_mon.h`
- Purpose: shared internal declarations for usbmon core, reader abstraction, and frontend registration.
- Important symbols: `struct mon_bus` tracks bus linkage, readers, debugfs/class devices, and counters; `struct mon_reader` is the callback carrier used by text/bin frontends; prototypes expose add/remove, bus lookup, and frontend init/add/del entry points.
- Dependencies/integration: includes only generic kernel types plus forward references to USB structures, keeping it usable across the usbmon implementation files.
- Risks/study notes: locking rules are partly encoded in comments rather than types; `mon_bus0` is a special global bus with semantics different from real buses.
