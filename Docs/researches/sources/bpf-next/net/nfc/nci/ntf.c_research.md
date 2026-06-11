# Research: sources/bpf-next/net/nfc/nci/ntf.c

Source group: `group-004119-c226849b3474`
Grouped report: `Docs/researches/groups/group-004119-c226849b3474_research.md`

## `sources/bpf-next/net/nfc/nci/ntf.c`
- Purpose: parser and handler for inbound NCI notification packets.
- Important symbols: notification handlers for `CORE_RESET`, connection credits/errors, `RF_DISCOVER`, `RF_INTF_ACTIVATED`, `RF_DEACTIVATE`, and `NFCEE_DISCOVER`; RF parameter extraction helpers for A/B/F/V poll and F listen modes; target/protocol accumulation via `nci_add_new_target` and `nci_add_new_protocol`.
- Dependencies: consumes controller state in `struct nci_dev`, updates connection credits and NFC target arrays, and calls NFC core APIs like `nfc_targets_found()` / `nfc_tm_activated()`.
- Integration role: converts asynchronous controller notifications into state transitions, discovered-target reporting, connection credit updates, and listen-mode activation signals.
- Risks: parsing is length-sensitive and returns errors on malformed notifications; unsupported `rf_tech_and_mode` or interface combinations are mostly logged and converted to protocol errors; activation stores general bytes/ATS into device-global buffers for later reporting.
- Study notes: `nci_rf_intf_activated_ntf_packet()` is the main activation state transition point and worth reading beside `rsp.c`’s discover/select response handling.
