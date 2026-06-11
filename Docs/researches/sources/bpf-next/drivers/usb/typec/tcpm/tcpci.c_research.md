# Research: sources/bpf-next/drivers/usb/typec/tcpm/tcpci.c

Source group: `group-003462-e215f59fba29`
Grouped report: `Docs/researches/groups/group-003462-e215f59fba29_research.md`

## `sources/bpf-next/drivers/usb/typec/tcpm/tcpci.c`
- **Purpose:** Generic TCPCI transport layer that wraps a compliant TCPC device in a `tcpc_dev` for TCPM, handling register protocol, IRQ decoding, and optional vendor hooks.
- **Key symbols/config:** `struct tcpci` stores `regmap`, alert mask, `tcpc_dev`, vendor `tcpci_data`, and optional orientation GPIO. Core callbacks include `tcpci_set_cc`, `tcpci_get_cc`, `tcpci_set_polarity`, `tcpci_set_vconn`, `tcpci_set_vbus`, `tcpci_set_pd_rx`, `tcpci_pd_transmit`, and `tcpci_start_toggling`. `tcpci_irq()` is the common alert handler: it loops until no unmasked alerts remain, dispatching CC/VBUS/RX/TX/hard-reset events to TCPM.
- **Dependencies/integration:** Depends heavily on `<linux/usb/tcpci.h>` register definitions and on optional vendor hooks in `struct tcpci_data` for non-standard behaviors such as contaminant checks, VBUS control, DRP toggling, FRS, orientation, and auto-discharge policy.
- **Risks:** This layer mixes generic TCPCI behavior with vendor escape hatches; correctness depends on each vendor hook obeying TCPCI expectations. Some behaviors are spec-version sensitive, such as transmit retry count and auto-discharge threshold computation.
- **Study notes:** Probe disables alerts before IRQ registration, optionally falls back to a GPIO if standard orientation output is unsupported, registers the TCPM port, then enables alerts last. `tcpci_register_port()` is also exported for vendor drivers building on the common core.
