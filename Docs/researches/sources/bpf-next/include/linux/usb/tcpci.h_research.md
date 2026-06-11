# Research: sources/bpf-next/include/linux/usb/tcpci.h

Source group: `group-003821-2716c2542ffc`
Grouped report: `Docs/researches/groups/group-003821-2716c2542ffc_research.md`

## `sources/bpf-next/include/linux/usb/tcpci.h`
- Purpose: register-level definitions and glue API for TCPCI-compliant USB Type-C Port Controllers.
- Important symbols: TCPC register offsets/bitfields, `struct tcpci_data`, registration/IRQ helpers, `tcpci_get_tcpm_port()`, and `tcpci_to_typec_cc()`.
- Dependencies/integration: sits between regmap-backed chip drivers and the higher-level TCPM policy engine; `tcpci_data` lets chip drivers override or extend standard TCPCI behavior.
- Risks/study notes: the header mixes pure register definitions with framework callbacks; several features are optional by capability bit or callback, so implementations must match hardware quirks carefully.
