# Research: sources/bpf-next/drivers/usb/typec/tcpm/tcpci_maxim.h

Source group: `group-003462-e215f59fba29`
Grouped report: `Docs/researches/groups/group-003462-e215f59fba29_research.md`

## `sources/bpf-next/drivers/usb/typec/tcpm/tcpci_maxim.h`
- **Purpose:** Maxim TCPCI vendor header shared by the Maxim-specific contaminant logic and likely its core driver.
- **Key symbols/config:** Defines vendor register addresses/bitfields for CC comparator/ADC/wet detection features, `enum contamiant_state`, and `struct max_tcpci_chip` that embeds `tcpci_data` plus Maxim-specific runtime state like `contaminant_state` and `veto_vconn_swap`.
- **Dependencies/integration:** Provides small inline raw regmap helpers and declares `max_contaminant_is_contaminant()`.
- **Risks:** The enum name is misspelled as `contamiant_state`; harmless in C, but notable when searching. The header assumes a specific embedding relationship between Maxim code and generic TCPCI state.
- **Study notes:** This file is the contract between generic-looking Maxim helpers and the underlying vendor driver implementation.
