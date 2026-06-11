# Research: sources/bpf-next/drivers/nfc/st-nci/se.c

Source group: `group-002926-d6b14aa2276f`
Grouped report: `Docs/researches/groups/group-002926-d6b14aa2276f_research.md`

## `sources/bpf-next/drivers/nfc/st-nci/se.c`
Purpose: Secure-element and HCI-network management for ST-NCI devices, including pipe discovery, NFCEE enable/disable, APDU routing, ATR parsing, and transaction/connectivity events.

Important symbols/configuration: gate/host/pipe constants, `st_nci_gates`, BWI/timeout calculation, `st_nci_hci_load_session`, SE control path `st_nci_control_se`, APDU callback flow in `st_nci_se_io`, and timeout recovery via soft/hard reset events.

Dependencies/integration: heavily uses NCI HCI helpers (`nci_hci_*`), NFCEE mode control, NFC SE notification APIs, and timers/completions in `st_nci_se_info`.

Risks/study notes: many paths depend on asynchronous HCI hot-plug and pipe-open events completing within timers. Transaction event parsing is careful but still trusts tags/lengths after basic checks. APDU timeout recovery alternates soft reset then hard reset across failures.
