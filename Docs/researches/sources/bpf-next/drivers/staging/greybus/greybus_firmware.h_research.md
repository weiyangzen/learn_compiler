# Research: sources/bpf-next/drivers/staging/greybus/greybus_firmware.h

Source group: `group-003317-2b69b7349fe6`
Grouped report: `Docs/researches/groups/group-003317-2b69b7349fe6_research.md`

## `sources/bpf-next/drivers/staging/greybus/greybus_firmware.h`
- Purpose: userspace ABI header for Greybus firmware-management ioctls.
- Important symbols/configuration: tag length `GB_FIRMWARE_U_TAG_MAX_SIZE`, user-visible load/status enums, packed ioctl payload structs, and ioctl numbers under `FW_MGMT_IOCTL_BASE`.
- Dependencies/integration: paired with `fw-management.c`, which translates these ioctls into Greybus firmware-management operations.
- Risks: user-visible status enums are separate from internal/protocol status names; callers must not mix `GB_FW_U_*` constants with internal `GB_FW_*` values from Greybus protocol headers.
- Study notes: this header is the stable contract for userspace tools performing firmware queries, downloads, validation, and mode switching.
