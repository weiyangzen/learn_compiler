# Research: sources/bpf-next/drivers/usb/typec/stusb160x.c

Source group: `group-003462-e215f59fba29`
Grouped report: `Docs/researches/groups/group-003462-e215f59fba29_research.md`

## `sources/bpf-next/drivers/usb/typec/stusb160x.c`
- **Purpose:** I2C driver for STUSB160x Type-C controllers, handling basic attach/detach, role/VCONN/VBUS management, and optional interrupt-driven runtime updates.
- **Key symbols/config:** `struct stusb160x` stores supplies, Type-C objects, selected port type/opmode, and `usb_role_switch`. The regmap config marks read-clear transition registers as `precious`/`volatile`. `stusb160x_attach()` registers a partner, optionally enables VBUS source supply, and updates Type-C power/data/VCONN roles.
- **Dependencies/integration:** Uses regmap, optional regulators (`vsys`, `vdd`, `vconn`), Type-C class APIs, and `fwnode_usb_role_switch_get()` when IRQs are present.
- **Risks:** No PD support here; `typec-power-opmode` rejects `TYPEC_PWR_MODE_PD`. Probe includes a `fw_devlink_purge_absent_suppliers()` workaround because the connector child node is parsed but not materialized as a device. Runtime behavior differs significantly depending on whether an IRQ exists.
- **Study notes:** Firmware can override chip-detected port type and advertised current via connector node properties. Suspend/resume re-syncs regcache and replays attach state.
