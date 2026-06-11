# Research: sources/bpf-next/drivers/nfc/nxp-nci/firmware.c

Source group: `group-002925-5373b9bfea56`
Grouped report: `Docs/researches/groups/group-002925-5373b9bfea56_research.md`

## `sources/bpf-next/drivers/nfc/nxp-nci/firmware.c`
- Purpose: NXP firmware-download engine for the generic NCI core.
- Important symbols: firmware command/result constants, `nxp_nci_fw_crc()`, `nxp_nci_fw_send_chunk()`, `nxp_nci_fw_send()`, `nxp_nci_fw_work()`, `nxp_nci_fw_recv_frame()`.
- Dependencies: request_firmware/release_firmware, transport `set_mode`/`write`, workqueue scheduling from `nxp_nci_info`, and completions for command-response waits.
- Integration role: parses big-endian frame headers from the firmware image, chunks them to PHY `max_payload`, waits for firmware responses with CRC/status checking, and reports completion through `nfc_fw_download_done()`.
- Risks: wait handling treats only timeout (`0`) as failure; an interrupted wait (`< 0`) falls through as success. File validation is limited to per-frame length checks, so malformed images can still drive confusing state transitions. Completion reports `(u32)-result`, which matches NFC FW API expectations but obscures signed errno flow.
- Study notes: a RESET firmware command is special-cased to reschedule work without waiting for a reply, matching bootloader behavior.
