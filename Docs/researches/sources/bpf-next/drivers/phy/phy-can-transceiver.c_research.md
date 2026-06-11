# Research: sources/bpf-next/drivers/phy/phy-can-transceiver.c

Source group: `group-002979-dc1cfa4d3d8e`
Grouped report: `Docs/researches/groups/group-002979-dc1cfa4d3d8e_research.md`

## `sources/bpf-next/drivers/phy/phy-can-transceiver.c`
Generic CAN transceiver PHY driver that models simple GPIO-controlled transceivers as generic PHYs.

Important symbols:
- `struct can_transceiver_data`: per-compatible feature flags (`STB`, `EN`, `DUAL_CH`, `SILENT`).
- `struct can_transceiver_priv`: optional mux state, channel count, flexible array of per-channel PHY objects.
- `struct can_transceiver_phy`: per-channel generic PHY plus optional GPIOs.
- `can_transceiver_phy_power_on()` / `_power_off()`: select mux, drive GPIOs into active or low-power states.
- `can_transceiver_phy_xlate()`: OF translator; single-channel nodes return channel 0 directly, dual-channel nodes require one phandle arg.

Dependencies:
- GPIO consumer API.
- Optional mux consumer API.
- Generic PHY framework.
- DT compatibles mapping different transceiver families to different control-line capabilities.

Integration role:
- Gives CAN controller drivers a uniform PHY handle for transceiver enable/standby/silent management.
- Supports both single-channel and dual-channel devices by instantiating one or two PHY objects from one platform device.
- Exposes `phy->attrs.max_link_rate` from an optional `max-bitrate` device property.

Risks:
- Power callbacks call `gpiod_set_value_cansleep()` even when a GPIO is absent; this relies on the GPIO API tolerating `NULL` descriptors.
- `devm_phy_create(dev, dev->of_node, ...)` is called once per channel with the same OF node, so channel distinction exists only in the custom xlate path.
- `max-bitrate` validation is weak: only zero is warned about when the read did not return `-EINVAL`.

Study notes: the driver is mostly a thin compatibility layer. The interesting part is how `of_device_id.data` drives per-compatible GPIO expectations and how the xlate path handles dual-channel transceivers.
