# Research: sources/bpf-next/drivers/extcon/extcon-ptn5150.c

Source group: `group-001285-4b70837d856e`
Grouped report: `Docs/researches/groups/group-001285-4b70837d856e_research.md`

## `sources/bpf-next/drivers/extcon/extcon-ptn5150.c`
Purpose: NXP PTN5150 USB-C CC logic driver exporting extcon USB/host state, programming a VBUS GPIO, and optionally controlling Type-C orientation and USB role-switch state.

Important symbols/configuration:
- `struct ptn5150_info` combines regmap, extcon, interrupt GPIO/IRQ, optional VBUS GPIO, `typec_switch`, and `usb_role_switch`.
- `ptn5150_check_state()` is the core state machine. It reads `PTN5150_REG_CC_STATUS`, decodes polarity and port attachment, updates extcon roles, toggles `vbus_gpiod`, sets orientation switch, and updates USB role switch.
- `ptn5150_irq_work()` clears interrupt status by reading `PTN5150_REG_INT_STATUS` and `PTN5150_REG_INT_REG_STATUS`; attach leads to full state check, otherwise it clears extcon state/orientation/role.
- `ptn5150_init_dev_type()` reads vendor/version and clears latched interrupts.
- Probe optionally gets IRQ from `i2c->irq` or an `"int"` GPIO and optionally a `"vbus"` GPIO.

Dependencies/integration:
- Uses regmap over I2C, extcon core, `usb_role_switch`, and `typec_switch`.
- DT must provide a `connector` child node if orientation switch lookup is needed; role switch is looked up first on the device, then via connector fwnode fallback.
- Resume simply schedules IRQ work to re-evaluate pending events.

Risks:
- `gpiod_set_value_cansleep(info->vbus_gpiod, ...)` is called without null checks in several paths after probe explicitly allows missing VBUS GPIO by setting `vbus_gpiod = NULL`; that is a likely null-deref path.
- `usb_role_switch_set_role()` and `typec_switch_set()` failures are logged but not recovered.
- Detach handling is interrupt-bit driven rather than full CC-status decode; behavior assumes attach vs detach interrupt semantics are reliable.

Study notes:
- The role naming is easy to misread: `PTN5150_DFP_ATTACHED` leads to `EXTCON_USB`/`USB_ROLE_DEVICE`, while `UFP_ATTACHED` leads to `EXTCON_USB_HOST`/`USB_ROLE_HOST`; the code treats the local port role from the controller’s perspective.
- Extcon properties are declared (`USB_VBUS`, `USB_TYPEC_POLARITY`) but visible code only drives extcon state, not these properties.
