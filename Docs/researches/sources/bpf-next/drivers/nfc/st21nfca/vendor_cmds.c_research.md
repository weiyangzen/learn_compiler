# Research: sources/bpf-next/drivers/nfc/st21nfca/vendor_cmds.c

Source group: `group-002926-d6b14aa2276f`
Grouped report: `Docs/researches/groups/group-002926-d6b14aa2276f_research.md`

## `sources/bpf-next/drivers/nfc/st21nfca/vendor_cmds.c`
Purpose: ST21NFCA vendor-command surface for factory/maintenance operations and loopback.

Important symbols/configuration: handlers for factory mode, HCI management data get/set, firmware/data load/reset, field generator, generic HCI param fetch, and loopback event round-trip via `vendor_info.req_completion`.

Dependencies/integration: registered through `nfc_hci_set_vendor_cmds`; uses HCI send/get helpers and netlink reply SKBs.

Risks/study notes: loopback waits on an event callback to populate `rx_skb`; reset restarts the LLC explicitly after sending the reset command asynchronously. Factory mode is stored in `hdev->quirks`.
