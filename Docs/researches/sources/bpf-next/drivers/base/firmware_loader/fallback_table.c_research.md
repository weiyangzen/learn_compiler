# Research: sources/bpf-next/drivers/base/firmware_loader/fallback_table.c

Source group: `group-001054-89e09c621558`
Grouped report: `Docs/researches/groups/group-001054-89e09c621558_research.md`

## `sources/bpf-next/drivers/base/firmware_loader/fallback_table.c`
- Purpose: stores global sysfs-fallback configuration and optionally registers its sysctl interface.
- Important symbols: exported `fw_fallback_config`, `register_firmware_config_sysctl()`, `unregister_firmware_config_sysctl()`.
- Defaults: `force_sysfs_fallback` follows `CONFIG_FW_LOADER_USER_HELPER_FALLBACK`; timeouts default to 60 seconds.
- Dependencies: `CONFIG_SYSCTL`, proc handlers `proc_douintvec_minmax`, and namespace export `"FIRMWARE_LOADER_PRIVATE"`.
- Integration role: backing state for timeout reads/writes and fallback policy checks in `fallback.c` and `sysfs.c`.
- Risks / study notes: only two booleans are exposed via sysctl here; timeout is managed elsewhere through `fw_fallback_config.loading_timeout`.
