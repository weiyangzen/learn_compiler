# Research: sources/bpf-next/drivers/phy/motorola/phy-cpcap-usb.c

Source group: `group-002979-dc1cfa4d3d8e`
Grouped report: `Docs/researches/groups/group-002979-dc1cfa4d3d8e_research.md`

## `sources/bpf-next/drivers/phy/motorola/phy-cpcap-usb.c`
USB PHY driver for Motorola CPCAP PMIC-backed devices. Main responsibilities:
- Expose a legacy `struct usb_phy` plus a generic PHY provider.
- Detect cable/OTG state from CPCAP interrupt registers and VBUS voltage.
- Switch shared pins/GPIO muxing between USB and debug UART modes.
- Notify MUSB via `musb_mailbox()`.

Important symbols:
- Register bit definitions for `CPCAP_REG_USBC1/2/3`.
- `struct cpcap_phy_ddata`: regmap, `usb_phy`, delayed work, optional pinctrl/GPIOs, IIO VBUS channel, regulator, state bits.
- `cpcap_phy_get_ints_state()`: snapshots CPCAP interrupt/status bits.
- `cpcap_usb_detect()`: core state machine for host/dock/device/UART fallback.
- `cpcap_usb_set_uart_mode()` / `cpcap_usb_set_usb_mode()`: register and mux sequencing.
- `cpcap_usb_init_interrupts()`: binds named IRQs like `"id_ground"`, `"vbusvld"`, `"dm"`, `"dp"`.

Dependencies visible in code:
- `regmap` from parent MFD.
- IIO voltage channel `"vbus"`.
- optional pinctrl states `"ulpi"`, `"utmi"`, `"uart"`.
- optional `"mode"` GPIO pair for line multiplexing.
- `vusb` regulator.
- MUSB mailbox API and old USB PHY API.

Integration role:
- Sits between CPCAP hardware state and MUSB OTG state.
- Uses a delayed-work debouncing model instead of doing heavy IRQ work inline.
- Registers both a generic PHY provider and a `usb_phy` device, reflecting mixed old/new USB PHY consumers.

Risks and notable behavior:
- `usb_add_phy_dev(&ddata->phy)` return value is ignored.
- Only VBUS IIO is initialized; `id` exists in the struct but is unused in visible code.
- Cable detection policy depends on a hard-coded VBUS threshold `> 3900`.
- The mode-switch sequencing is hardware-specific and assumes optional GPIO/pinctrl side effects.
- IRQ handler uses `atomic_t active` as a coarse removal guard; actual state changes happen asynchronously in delayed work.

Study notes: the core of the driver is `cpcap_usb_detect()`. Read it as a priority-ordered OTG policy engine: keep supplying VBUS if already host, special-case dock mode, otherwise choose host/device/UART fallback and reprogram CPCAP + muxing.
