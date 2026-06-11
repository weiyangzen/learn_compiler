# Research: sources/bpf-next/drivers/nfc/s3fwrn5/core.c

Source group: `group-002926-d6b14aa2276f`
Grouped report: `Docs/researches/groups/group-002926-d6b14aa2276f_research.md`

## `sources/bpf-next/drivers/nfc/s3fwrn5/core.c`
Purpose: Main NCI-facing driver logic for Samsung S3FWRN5, including mode transitions, firmware update entry, and NCI device registration.

Important symbols/configuration: protocol mask `S3FWRN5_NFC_PROTOCOLS`; firmware helpers `s3fwrn5_firmware_init/update`; NCI lifecycle ops `s3fwrn5_nci_open/close/send/post_setup`; exported entry points `s3fwrn5_probe`, `s3fwrn5_remove`, `s3fwrn5_recv_frame`.

Dependencies/integration: depends on abstract PHY ops from `s3fwrn5.h`, firmware support from `firmware.c`, proprietary NCI RF config from `nci.c`, and the generic NCI core (`nci_allocate_device`, `nci_core_reset/init`).

Risks/study notes: mode handling is central: only `S3FWRN5_MODE_NCI` permits normal transmit, firmware update temporarily switches to `MODE_FW`, then forces a reset/init. `post_setup` silently skips bootloader flow if firmware file is unavailable.
