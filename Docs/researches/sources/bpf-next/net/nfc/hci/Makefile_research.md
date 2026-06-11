# Research: sources/bpf-next/net/nfc/hci/Makefile

Source group: `group-004118-95e2571b4dd5`
Grouped report: `Docs/researches/groups/group-004118-95e2571b4dd5_research.md`

## `sources/bpf-next/net/nfc/hci/Makefile`
Build manifest for the NFC HCI layer. It shows the object composition of the HCI implementation and the optional SHDLC transport.

Important configuration: `obj-$(CONFIG_NFC_HCI) += hci.o`; core HCI objects are `core.o hcp.o command.o llc.o llc_nop.o`, with `llc_shdlc.o` added only when `CONFIG_NFC_SHDLC` is set. This makes `hci.o` a composite object, not a single source file.

Dependencies/integration: directly matches `hci/Kconfig` toggles and plugs into the parent `net/nfc/Makefile` via `obj-$(CONFIG_NFC_HCI) += hci/`. It is purely build wiring.

Risks/study notes: useful mainly for mapping which source files are part of the HCI image and which are transport-conditional. No runtime behavior is defined here, but it defines link boundaries for symbol resolution.
