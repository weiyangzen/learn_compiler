# Research: sources/bpf-next/net/nfc/Kconfig

Source group: `group-004118-95e2571b4dd5`
Grouped report: `Docs/researches/groups/group-004118-95e2571b4dd5_research.md`

## `sources/bpf-next/net/nfc/Kconfig`
Top-level Kconfig for the NFC networking subtree. It gates the NFC core, the digital protocol stack, and inclusion of the NCI/HCI and driver Kconfig trees.

Important configuration: `CONFIG_NFC` builds the base subsystem as `nfc`; `CONFIG_NFC_DIGITAL` builds `nfc_digital` and selects `CRC_CCITT` plus `CRC_ITU_T`. It then sources `net/nfc/nci/Kconfig`, `net/nfc/hci/Kconfig`, and `drivers/nfc/Kconfig`.

Dependencies/integration: `NFC_DIGITAL` depends on `NFC`; `NFC` has a permissive `RFKILL || !RFKILL` dependency so the menu is always available. Build outputs line up with the `net/nfc/Makefile`.

Risks/study notes: this file is mostly build topology, but the CRC selections are directly relevant to the visible digital stack’s checksum helpers. Module names exposed here (`nfc`, `nfc_digital`) matter for runtime packaging and autoloading.
