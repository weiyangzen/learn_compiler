# Research: sources/bpf-next/drivers/nfc/s3fwrn5/firmware.h

Source group: `group-002926-d6b14aa2276f`
Grouped report: `Docs/researches/groups/group-002926-d6b14aa2276f_research.md`

## `sources/bpf-next/drivers/nfc/s3fwrn5/firmware.h`
Purpose: Declares firmware protocol constants, packet layouts, parsed firmware image metadata, and firmware API surface.

Important symbols/configuration: wire structs like `s3fwrn5_fw_header`, bootinfo/update command payloads, `s3fwrn5_fw_image`, and mutable session state in `s3fwrn5_fw_info`.

Dependencies/integration: included by both the core driver and firmware implementation; also ties into `struct nci_dev` and firmware-name sizing via `NFC_FIRMWARE_NAME_MAXSIZE`.

Risks/study notes: structures are not explicitly `__packed`; layout assumptions rely on UAPI-sized integer fields. `parity` and `rsp` are per-session state and must be serialized by caller logic.
