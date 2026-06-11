# Research: sources/bpf-next/drivers/nfc/st21nfca/se.c

Source group: `group-002926-d6b14aa2276f`
Grouped report: `Docs/researches/groups/group-002926-d6b14aa2276f_research.md`

## `sources/bpf-next/drivers/nfc/st21nfca/se.c`
Purpose: Secure-element control, APDU routing, timeout recovery, and connectivity/transaction event handling for ST21NFCA.

Important symbols/configuration: activation/deactivation events, ATR/BWI parsing, `st21nfca_hci_control_se`, `st21nfca_hci_se_io`, timeout work `st21nfca_se_wt_work`, and event handlers for connectivity and APDU reader gates.

Dependencies/integration: uses HCI events/params, NFC SE APIs, timers, completions, and workqueues; attached via the HCI ops table in `core.c`.

Risks/study notes: APDU timeouts schedule work that alternates soft and hard reset recovery. Activation waits on hot-plug plus host-list queries, so failures can be timing-dependent.
