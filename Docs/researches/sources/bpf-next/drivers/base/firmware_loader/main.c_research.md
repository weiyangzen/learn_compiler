# Research: sources/bpf-next/drivers/base/firmware_loader/main.c

Source group: `group-001054-89e09c621558`
Grouped report: `Docs/researches/groups/group-001054-89e09c621558_research.md`

## `sources/bpf-next/drivers/base/firmware_loader/main.c`
- Purpose: main firmware loader implementation: direct file lookup, built-in lookup, compressed firmware support, request batching, caching, async APIs, and suspend/resume/shutdown interactions.
- Important symbols: `_request_firmware()`, `request_firmware*()` family, `release_firmware()`, `alloc_lookup_fw_priv()`, `assign_fw()`, `fw_cache`, `fw_lock`, decompression helpers for `.zst`/`.xz`, and PM cache helpers under `CONFIG_FW_CACHE`.
- Lookup order visible here: built-in firmware first, then filesystem paths (custom module/cmdline path, `/lib/firmware/updates/...`, `/lib/firmware/...`), then optional compressed variants, then platform fallback, then sysfs fallback.
- Dependencies: kernel file loader in init namespace, security hooks, async work, PM notifiers/syscore/reboot notifiers, devres for tracking cacheable firmware names, and compression libraries.
- Integration role: public firmware API implementation used by drivers across the kernel; cooperates with `sysfs.c` for helper fallback and with `builtin/main.c` for linked firmware.
- Risks / study notes: concurrent same-name requests can batch onto one `fw_priv` unless marked `NOCACHE` or `PARTIAL`; failed batched requests are aborted through shared state; partial reads disable decompression/platform/sysfs fallback; path sanitization rejects names containing `..` path components; async `request_firmware_nowait()` pins both module and device until callback completion.
