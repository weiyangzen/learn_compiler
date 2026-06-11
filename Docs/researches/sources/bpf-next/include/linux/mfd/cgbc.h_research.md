# Research: sources/bpf-next/include/linux/mfd/cgbc.h

Source group: `group-003774-7007ae947668`
Grouped report: `Docs/researches/groups/group-003774-7007ae947668_research.md`

## `sources/bpf-next/include/linux/mfd/cgbc.h`
- Purpose: shared definitions for the Congatec Board Controller MFD interface.
- Important symbols: `struct cgbc_version`, `struct cgbc_device_data`, and the command entry point `cgbc_command()`.
- Dependencies/integration: exposes two MMIO pointers (`io_session`, `io_cmd`), session state, version info, and a mutex; this is the coordination object for any children issuing board-controller commands.
- Risks: the header guard is broken in the visible code: `#ifndef _LINUX_MFD_CGBC_H_` is present, but there is no matching `#define`. That makes multiple inclusion possible and is an actual correctness issue. The generic `void *cmd` / `void *data` API also pushes type-safety to callers.
- Study notes: this is a protocol-oriented header, not a register map. The session field and lock imply serialized command transactions against firmware.
