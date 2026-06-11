# Research: sources/bpf-next/drivers/nfc/st21nfca/core.c

Source group: `group-002926-d6b14aa2276f`
Grouped report: `Docs/researches/groups/group-002926-d6b14aa2276f_research.md`

## `sources/bpf-next/drivers/nfc/st21nfca/core.c`
Purpose: Main HCI driver for ST21NFCA, including session restoration, polling configuration, target discovery, transceive dispatch, DEP setup, and secure-element hookups.

Important symbols/configuration: proprietary gates/constants, persistent gate map `st21nfca_gates`, open/close/ready ops, start/stop poll logic, target parsers for ISO14443A/F and ISO15693, and HCI op table `st21nfca_hci_ops`.

Dependencies/integration: built atop `nfc_hci`, uses DEP helpers from `dep.c`, SE helpers from `se.c`, vendor hooks from `vendor_cmds.c`, and transport callbacks via `nfc_phy_ops`.

Risks/study notes: polling code uses gate constants as bitmasks when comparing with protocol masks, which is non-obvious and worth verifying against caller conventions. Session recovery reconstructs pipe mappings dynamically rather than clearing them.
