# Research: sources/bpf-next/drivers/usb/typec/tcpm/fusb302.c

Source group: `group-003462-e215f59fba29`
Grouped report: `Docs/researches/groups/group-003462-e215f59fba29_research.md`

## `sources/bpf-next/drivers/usb/typec/tcpm/fusb302.c`
- **Purpose:** Fairchild FUSB302 Type-C port controller driver integrating with TCPM, including CC management, PD TX/RX, IRQ handling, optional extcon-based current limit probing, and debug logging.
- **Key symbols/config:** `struct fusb302_chip` holds TCPM callbacks, VBUS regulator, IRQ/workqueue state, CC state, and optional debugfs log buffer. The file implements the `tcpc_dev` callback surface directly (`set_cc`, `get_cc`, `set_vconn`, `set_vbus`, `set_pd_rx`, `pd_transmit`, `start_toggling`, etc.). `fusb302_irq_work()` is the central interrupt decoder for CC changes, toggling completion, VBUS, and PD events.
- **Dependencies/integration:** Uses SMBus byte/block I/O rather than regmap, the TCPM core, regulator framework, optional extcon charger detection, optional debugfs, and optional DRM DP HPD bridge creation from the connector fwnode.
- **Risks:** Considerable state is software-maintained and synchronized manually with `mutex`, spinlock, delayed work, and workqueue; ordering bugs would be easy here. PD message parsing/transmit is token-based and chip-specific. Audio accessory is explicitly unsupported in TOGDONE handling.
- **Study notes:** If the platform lacks a `connector` child node, the driver synthesizes one with a software fwnode and default source/sink PDOs. Suspend/resume only gates IRQ work; no deep chip re-init is done there.
