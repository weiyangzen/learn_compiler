# Research: sources/bpf-next/drivers/base/firmware_loader/Kconfig

Source group: `group-001054-89e09c621558`
Grouped report: `Docs/researches/groups/group-001054-89e09c621558_research.md`

## `sources/bpf-next/drivers/base/firmware_loader/Kconfig`
- Purpose: configuration surface for the firmware loader subsystem, built-in firmware embedding, sysfs fallback, compression, caching, upload, and Rust abstractions.
- Important symbols/configs: `FW_LOADER`, `FW_LOADER_DEBUG`, `EXTRA_FIRMWARE`, `EXTRA_FIRMWARE_DIR`, `FW_LOADER_USER_HELPER`, `FW_LOADER_USER_HELPER_FALLBACK`, `FW_LOADER_COMPRESS_{XZ,ZSTD}`, `FW_CACHE`, `FW_UPLOAD`, `RUST_FW_LOADER_ABSTRACTIONS`.
- Dependencies expressed here: `FW_LOADER_DEBUG` requires `DYNAMIC_DEBUG`; compression selects decompressor libs; sysfs fallback/upload select internal paged-buffer and sysfs support; `FW_CACHE` depends on `PM_SLEEP`.
- Integration role: drives which objects in the loader Makefiles are linked and which runtime features/ABIs exist.
- Risks / study notes: help text explicitly documents that direct filesystem lookup is primary, sysfs fallback is legacy/opt-in, built-in firmware takes precedence over filesystem lookup, and compressed built-in firmware is unsupported.
