# Research: sources/bpf-next/drivers/base/firmware_loader/sysfs.h

Source group: `group-001054-89e09c621558`
Grouped report: `Docs/researches/groups/group-001054-89e09c621558_research.md`

## `sources/bpf-next/drivers/base/firmware_loader/sysfs.h`
- Purpose: shared declarations for firmware sysfs fallback/upload code.
- Important symbols: `struct firmware_fallback_config`, `struct fw_sysfs`, timeout getter/setter inlines, `fw_load_abort()`, registration APIs, and optional upload attribute/function declarations.
- Configuration behavior: extensive stubbing under `CONFIG_FW_LOADER_SYSFS`, `CONFIG_FW_LOADER_USER_HELPER`, `CONFIG_SYSCTL`, and `CONFIG_FW_UPLOAD`.
- Dependencies: `firmware.h`, `struct device`, and imported namespace `"FIRMWARE_LOADER_PRIVATE"`.
- Integration role: common contract between `sysfs.c`, `fallback*.c`, and upload support.
- Risks / study notes: `struct fw_sysfs` stores both the visible device and private request/upload state; callers must handle no-op stubs when sysfs support is compiled out.
