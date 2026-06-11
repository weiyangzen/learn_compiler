# Research: sources/bpf-next/net/nfc/digital_technology.c

Source group: `group-004118-95e2571b4dd5`
Grouped report: `Docs/researches/groups/group-004118-95e2571b4dd5_research.md`

## `sources/bpf-next/net/nfc/digital_technology.c`
Implements technology-specific discovery/listen flows outside NFC-DEP: NFCA anticollision/select, NFCB SENSB/ATTRIB, NFCF SENSF, ISO15693 inventory, ISO-DEP start-of-data handling, and target-mode listen responders for A/F. It is the protocol front-end feeding `digital_target_found()` and DEP activation.

Key symbols: packed request/response structs for SDD/SEL/SENSB/ATTRIB/SENSF/ISO15693, initiator entry points like `digital_in_send_sens_req()` / `_sensb_req()` / `_sensf_req()` / `_iso15693_inv_req()`, and target-mode responders like `digital_tg_recv_sens_req()` / `_sensf_req()` / `_md_req()`. ISO-DEP helpers `digital_in_iso_dep_pull_sod()` and `_push_sod()` are also here.

Dependencies/integration: uses `digital.h` plus the orchestration in `digital_core.c`; successful discovery feeds `digital_target_found()` or subsequent DEP setup in `digital_dep.c`. Target-mode flows re-enter DEP handling through `digital_tg_recv_atr_req()`.

Risks/study notes: many wire-format decisions depend on whether hardware provides CRC, so the same technology path can frame differently. Some paths intentionally ignore or simplify parts of the spec, such as target-mode SEL handling and lack of ISO-DEP R/S-block support, which is important when judging interoperability limits.
