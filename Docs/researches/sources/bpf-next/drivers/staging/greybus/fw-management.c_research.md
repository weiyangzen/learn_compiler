# Research: sources/bpf-next/drivers/staging/greybus/fw-management.c

Source group: `group-003317-2b69b7349fe6`
Grouped report: `Docs/researches/groups/group-003317-2b69b7349fe6_research.md`

## `sources/bpf-next/drivers/staging/greybus/fw-management.c`
- Purpose: userspace-facing firmware-management protocol driver. It exposes one character device per interface and translates ioctls into Greybus management operations and mode-switch requests.
- Important symbols: `struct fw_mgmt` holds connection state, request ID allocator, completion, char-device metadata, disable flag, and state for interface/backend firmware transactions; `fw_mgmt_ioctl()` is the main command dispatcher.
- Configuration/protocol details: default timeout is `FW_MGMT_TIMEOUT_MS` and can be changed with `FW_MGMT_IOC_SET_TIMEOUT_MS`; request IDs are `1..255`; supported ioctls cover interface version, backend version, load+validate, backend update, timeout set, and mode switch.
- Dependencies/integration: relies on `greybus_firmware.h` userspace ABI structs/macros, Greybus sync ops, unsolicited request handlers `GB_FW_MGMT_TYPE_LOADED_FW` and `GB_FW_MGMT_TYPE_BACKEND_FW_UPDATED`, runtime PM, char-device/class registration, and global `fw_mgmt_list` lookup by `cdev`.
- Risks: completions are reused for multiple ioctls, so serialization via `fw_mgmt->mutex` is essential; after timeout the request ID is not explicitly reclaimed in the timeout path shown here, so behavior depends on later unsolicited completion or teardown; mode-switch permanently blocks future ioctls once started.
- Study notes: this is the control-plane ABI file. Compare `greybus_firmware.h` status constants to internal protocol statuses here; they are related but not named identically.
