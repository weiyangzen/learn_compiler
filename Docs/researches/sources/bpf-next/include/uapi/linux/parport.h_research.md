# Research: sources/bpf-next/include/uapi/linux/parport.h

Source group: `group-003878-ee2e5a2d5cc0`
Grouped report: `Docs/researches/groups/group-003878-ee2e5a2d5cc0_research.md`

## `sources/bpf-next/include/uapi/linux/parport.h`
Purpose: public constants for parallel-port hardware capabilities, IEEE 1284 modes, and status/control bits. The main content is mode/status/control macros, `parport_device_class`, and capability bitfields like `PARPORT_MODE_*` and `IEEE1284_MODE_*`; there are no structs or ioctls here. Risks/study: this is a shared vocabulary header, so value collisions and bit meanings matter more than code flow; userspace must already know which higher-level interfaces consume these flags.
