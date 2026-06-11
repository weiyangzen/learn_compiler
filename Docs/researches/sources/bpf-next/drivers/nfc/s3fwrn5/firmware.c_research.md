# Research: sources/bpf-next/drivers/nfc/s3fwrn5/firmware.c

Source group: `group-002926-d6b14aa2276f`
Grouped report: `Docs/researches/groups/group-002926-d6b14aa2276f_research.md`

## `sources/bpf-next/drivers/nfc/s3fwrn5/firmware.c`
Purpose: Implements the bootloader protocol for Samsung firmware download and image parsing.

Important symbols/configuration: message prep/send helpers (`s3fwrn5_fw_prep_msg`, `s3fwrn5_fw_send_msg`), update steps (`_get_bootinfo`, `_enter_update_mode`, `_update_sector`, `_complete_update_mode`), image parser `s3fwrn5_fw_request_firmware`, version comparison, and SHA-1 digesting before download.

Dependencies/integration: uses firmware blobs from userspace (`request_firmware`), SHA-1 from `crypto/sha1.h`, completion-based reply matching, and transport writes via `s3fwrn5_write`.

Risks/study notes: firmware header offsets are trusted after only a minimum-size check; there is no visible bounds validation for embedded offsets/sizes. `s3fwrn5_fw_get_base_addr` hardcodes supported hardware versions, so unsupported revisions fail update setup.
