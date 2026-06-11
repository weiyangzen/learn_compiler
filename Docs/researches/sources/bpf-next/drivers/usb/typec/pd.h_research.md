# Research: sources/bpf-next/drivers/usb/typec/pd.h

Source group: `group-003462-e215f59fba29`
Grouped report: `Docs/researches/groups/group-003462-e215f59fba29_research.md`

## `sources/bpf-next/drivers/usb/typec/pd.h`
- **Purpose:** Internal header defining the concrete `usb_power_delivery` and `usb_power_delivery_capabilities` objects used by `pd.c`.
- **Key symbols/config:** `struct usb_power_delivery` stores `dev`, numeric `id`, PD `revision`, and optional `version`. `struct usb_power_delivery_capabilities` links a capabilities device to its parent PD object and `typec_role`.
- **Dependencies/integration:** Includes core device and Type-C headers; provides `to_usb_power_delivery*()` container helpers and init/exit/find prototypes.
- **Risks:** This is internal shape definition, so any external code depending on layout would be tightly coupled.
- **Study notes:** The header is intentionally small; most behavior lives in `pd.c`.
