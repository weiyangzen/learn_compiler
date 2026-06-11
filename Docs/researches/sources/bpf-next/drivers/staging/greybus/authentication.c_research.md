# Research: sources/bpf-next/drivers/staging/greybus/authentication.c

Source group: `group-003316-e070d19f23f8`
Grouped report: `Docs/researches/groups/group-003316-e070d19f23f8_research.md`

## `sources/bpf-next/drivers/staging/greybus/authentication.c`
- Purpose: Greybus Component Authentication Protocol driver exposing per-interface CAP operations through character devices.
- Important symbols: `struct gb_cap`, ioctl handlers for `CAP_IOC_GET_ENDPOINT_UID`, `CAP_IOC_GET_IMS_CERTIFICATE`, `CAP_IOC_AUTHENTICATE`, connection lifecycle `gb_cap_connection_init()/exit()`, class `gb_authenticate`.
- Dependencies/integration: sits on Greybus connections and runtime PM, creates `/dev` nodes with one minor per interface, and uses CAP request/response structs from `greybus_authentication.h`.
- Risks: lifetime is subtle but explicit: list lookup takes a kref, disconnect sets `disabled` under `cap->mutex`, then removes from the global list. Any changes here need to preserve that ordering. All ioctls are serialized, so long authentication operations block other users of the same interface.
- Study notes: `GB_OPERATION_FLAG_SHORT_RESPONSE` is used for variable-length certificate/signature responses; userspace provides the output buffers inside the ioctl structs.
