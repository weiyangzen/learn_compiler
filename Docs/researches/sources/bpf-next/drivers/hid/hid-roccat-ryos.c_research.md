# Research: sources/bpf-next/drivers/hid/hid-roccat-ryos.c

Source group: `group-001865-01eef3c6c03d`
Grouped report: `Docs/researches/groups/group-001865-01eef3c6c03d_research.md`

## `sources/bpf-next/drivers/hid/hid-roccat-ryos.c`
Purpose: Roccat Ryos MK/Glow/Pro keyboard driver exposing a broad binary sysfs configuration surface and forwarding special report number 3 packets to userspace through the Roccat char device. It otherwise delegates device transport to the shared helper layer.

Important symbols/configuration: many `ROCCAT_COMMON2_BIN_ATTRIBUTE_*` macros declare keys, macros, lighting, reset, talk, stored/custom lights, and profile blobs; `RYOS_USB_INTERFACE_PROTOCOL` gates the special handling; `ryos_raw_event()` only forwards reports with `data[0] == 3`. Runtime state is just `struct roccat_common2_device`.

Integration role and risks: this is a common-Roccat keyboard management driver, not a custom input mapper. Risks are opaque large binary payloads, strict reliance on interface protocol 0, and no semantic validation of special reports before forwarding.

Study notes: compared with Isku, Ryos leans more heavily on the generic common macros and less on cached per-device state.
