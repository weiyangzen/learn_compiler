# Research: sources/bpf-next/drivers/staging/greybus/firmware.h

Source group: `group-003317-2b69b7349fe6`
Grouped report: `Docs/researches/groups/group-003317-2b69b7349fe6_research.md`

## `sources/bpf-next/drivers/staging/greybus/firmware.h`
- Purpose: internal header for Greybus firmware-management, firmware-download, and CAP/authentication support.
- Important symbols/configuration: `FW_NAME_PREFIX` and `FW_NAME_SIZE` define firmware filename construction limits; declarations split initialization and connection lifecycle by subprotocol (`fw_mgmt_*`, `gb_fw_download_*`, `cap_*`).
- Dependencies/integration: includes `<linux/greybus.h>` and is shared by `fw-core.c`, `fw-download.c`, and `fw-management.c`.
- Risks: `FW_NAME_SIZE` is manually derived from the formatted firmware filename layout, so any naming format change must keep this constant in sync.
- Study notes: this header is the coordination point showing that the firmware bundle driver is a multiprotocol container, not a single-protocol endpoint.
