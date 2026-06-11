# Research: sources/bpf-next/include/linux/maple.h

Source group: `group-003772-ef13a84daf67`
Grouped report: `Docs/researches/groups/group-003772-ef13a84daf67_research.md`

## `sources/bpf-next/include/linux/maple.h`
Declares the SH/Dreamcast Maple bus core data structures and command/response enums. Important symbols are the bus protocol enums (`maple_code`, `maple_file_errors`), transport objects (`maple_buffer`, `mapleq`), device descriptors (`maple_devinfo`, `maple_device`, `maple_driver`), and helper registration/packet APIs like `maple_driver_register()` and `maple_add_packet()`.
It depends on architecture-specific `<mach/maple.h>` plus the generic driver model. Integration role is a classic subsystem header for Maple controller/client drivers; risk areas are packed protocol assumptions, callback-driven async behavior, and the use of embedded `struct device` objects with custom busy/wait semantics.
