# Research: sources/bpf-next/drivers/net/ipa/ipa_qmi_msg.h

Source group: `group-002685-3c7c12c5eebb`
Grouped report: `Docs/researches/groups/group-002685-3c7c12c5eebb_research.md`

## `sources/bpf-next/drivers/net/ipa/ipa_qmi_msg.h`
- Defines the wire-format structs, message IDs, and size constants for the AP/modem IPA QMI protocol.
- Important symbols: message IDs `0x20/0x21/0x22/0x35`; fixed max receive sizes; `struct ipa_init_modem_driver_req` encodes the memory layout, endpoints, and SSR/UC state the AP sends to the modem.
- Risks/study notes: comments distinguish fields whose “end” means byte end vs maximum array index; this header is intended to be private to QMI code, so changes here are protocol changes.
