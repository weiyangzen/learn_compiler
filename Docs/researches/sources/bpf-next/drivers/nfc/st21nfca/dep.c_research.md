# Research: sources/bpf-next/drivers/nfc/st21nfca/dep.c

Source group: `group-002926-d6b14aa2276f`
Grouped report: `Docs/researches/groups/group-002926-d6b14aa2276f_research.md`

## `sources/bpf-next/drivers/nfc/st21nfca/dep.c`
Purpose: Implements NFC-DEP peer-to-peer logic for ST21NFCA in both target and initiator roles.

Important symbols/configuration: ATR/PSL/DEP packet structs, PFB bit helpers, target-mode handlers (`st21nfca_tm_*`), initiator-mode send/receive paths (`st21nfca_im_send_atr_req`, `st21nfca_im_send_dep_req`), and deferred TX work.

Dependencies/integration: plugs into HCI event and transceive callbacks from `core.c`, uses generic NFC DEP helpers (`nfc_dep_link_is_up`, `nfc_tm_data_received`, `nfc_tm_activated`).

Risks/study notes: packet parsing is manual and length-sensitive. Timeout/PNI handling is stateful in `dep_info`; malformed or unexpected PDUs mostly log and continue rather than forcing link reset.
