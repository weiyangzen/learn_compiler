# Research: sources/bpf-next/drivers/nfc/st-nci/vendor_cmds.c

Source group: `group-002926-d6b14aa2276f`
Grouped report: `Docs/researches/groups/group-002926-d6b14aa2276f_research.md`

## `sources/bpf-next/drivers/nfc/st-nci/vendor_cmds.c`
Purpose: Exposes ST-specific maintenance and factory operations as NFC vendor commands over generic netlink.

Important symbols/configuration: vendor subcommand handlers for factory mode, HCI/NCI management data get/set, firmware update start/end, direct load, loopback, VDC measurement/comparison, and manufacturer-specific info.

Dependencies/integration: uses `nci_set_vendor_cmds`, generic netlink reply helpers (`nfc_vendor_cmd_alloc_reply_skb`, `nfc_vendor_cmd_reply`), and HCI/NCI command helpers.

Risks/study notes: firmware update flow toggles `dev->fw_download_in_progress`; `HCI_DM_DIRECT_LOAD` refuses unless a prior start succeeded. Several commands blindly return raw device payloads to userspace.
