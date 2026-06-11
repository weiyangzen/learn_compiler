# Research: sources/bpf-next/drivers/gpu/drm/qxl/qxl_dev.h

Source group: `group-001770-172f0966dba1`
Grouped report: `Docs/researches/groups/group-001770-172f0966dba1_research.md`

## `sources/bpf-next/drivers/gpu/drm/qxl/qxl_dev.h`
- Core ABI header copied from `spice-protocol`, defining the packed ROM/RAM layout, command structures, cursor/image formats, ring headers, and monitor config schema shared with the device.
- Important symbols: `struct qxl_rom`, `struct qxl_ram_header`, `struct qxl_command`, `struct qxl_drawable`, `struct qxl_surface_cmd`, `struct qxl_monitors_config`, IO port enum values, interrupt bits, and format enums.
- Dependencies: only Linux integer types; `#pragma pack(push, 1)` makes binary layout stability explicit.
- Integration role: every ring write, RAM header access, ioctl relocation, and host/guest object encoding depends on these definitions being ABI-accurate.
- Risks/study notes: comments repeatedly say “append only” for compatibility; any field reordering breaks the device ABI. Endianness is implicitly little-endian on-the-wire, and packed accesses can be fragile on unusual architectures.
