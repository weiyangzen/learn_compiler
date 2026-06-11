# Research: sources/bpf-next/include/linux/firmware.h

Source group: `group-003756-4d8288c50e83`
Grouped report: `Docs/researches/groups/group-003756-4d8288c50e83_research.md`

## `sources/bpf-next/include/linux/firmware.h`
- Purpose: generic kernel firmware-loader API, including classic firmware fetch and newer firmware upload support.
- Important symbols: `struct firmware`, request/release functions (`request_firmware*`, `release_firmware`), `firmware_request_builtin()`, upload-side `enum fw_upload_err`, `struct fw_upload`, `struct fw_upload_ops`, `firmware_upload_register()`, and cleanup macro `DEFINE_FREE(firmware, ...)`.
- Dependencies/integration: front-door API for drivers using built-in firmware blobs, userspace firmware loader, platform fallback, direct/buffered requests, async callbacks, and sysfs-backed upload flows; heavily config-gated by `CONFIG_FW_LOADER` / `CONFIG_FW_UPLOAD`.
- Risks/study notes: disabled-config stubs generally return `-EINVAL`, not `-EOPNOTSUPP`. Upload callbacks have strict semantics: `prepare`, repeated `write`, `poll_complete`, async `cancel`, optional `cleanup`. The `struct firmware` has private loader fields drivers must not touch.
