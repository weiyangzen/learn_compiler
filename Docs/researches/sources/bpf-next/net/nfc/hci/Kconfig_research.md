# Research: sources/bpf-next/net/nfc/hci/Kconfig

Source group: `group-004118-95e2571b4dd5`
Grouped report: `Docs/researches/groups/group-004118-95e2571b4dd5_research.md`

## `sources/bpf-next/net/nfc/hci/Kconfig`
Kconfig for the NFC HCI layer. It enables the HCI implementation and an optional SHDLC link layer.

Important configuration: `CONFIG_NFC_HCI` depends on `NFC` and builds a tristate HCI stack; `CONFIG_NFC_SHDLC` depends on `NFC_HCI`, selects `CRC_CCITT`, and is a bool for SHDLC transport support. Module/build naming is implied by the corresponding Makefile.

Dependencies/integration: sourced from the top-level NFC Kconfig. SHDLC selection only appears when HCI is enabled.

Risks/study notes: small file, but it explains why `hci/Makefile` conditionally adds `llc_shdlc.o`. The CRC selection is a build-time dependency for that transport.
