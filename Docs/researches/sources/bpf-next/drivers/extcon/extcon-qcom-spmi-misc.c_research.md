# Research: sources/bpf-next/drivers/extcon/extcon-qcom-spmi-misc.c

Source group: `group-001285-4b70837d856e`
Grouped report: `Docs/researches/groups/group-001285-4b70837d856e_research.md`

## `sources/bpf-next/drivers/extcon/extcon-qcom-spmi-misc.c`
Purpose: lightweight Qualcomm PM8941-style USB extcon driver that derives USB host/device presence from IRQ line levels for USB ID and VBUS.

Important symbols/configuration:
- `struct qcom_usb_extcon_info` holds the extcon instance, optional ID/VBUS IRQs, and a delayed debounce work item.
- `qcom_usb_extcon_detect_cable()` reads line level with `irq_get_irqchip_state()`, sets SuperSpeed property (`EXTCON_PROP_USB_SS`) to true whenever the relevant signal is active, and synchronizes USB/USB_HOST extcon state.
- Probe allocates/registers extcon, advertises `EXTCON_PROP_USB_SS` capability for both cables, requests `"usb_id"` and `"usb_vbus"` IRQs if present, and performs immediate initial detection.
- Suspend/resume only toggle wake capability on the two IRQs.

Dependencies/integration:
- No GPIO or register I/O; it depends entirely on named platform IRQs and the IRQ chip’s line-level query support.
- Extcon exports just USB and USB host roles.

Risks:
- SuperSpeed property is always set to `true` when active, so it is a capability hint rather than an actual negotiated speed signal.
- `irq_get_irqchip_state()` failure aborts the rest of detection for that work run.
- If both IRQs are absent, probe fails; if one is absent, semantics degrade to whichever signal is present.

Study notes:
- This is structurally a platform-IRQ analogue of `extcon-usb-gpio.c`: same debounce-through-delayed-work pattern, but no GPIO dependency and state is sampled through irqchip line state.
