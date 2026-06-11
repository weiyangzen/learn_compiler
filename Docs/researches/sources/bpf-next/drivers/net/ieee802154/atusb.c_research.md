# Research: sources/bpf-next/drivers/net/ieee802154/atusb.c

Source group: `group-002682-d96e57826743`
Grouped report: `Docs/researches/groups/group-002682-d96e57826743_research.md`

## `sources/bpf-next/drivers/net/ieee802154/atusb.c`
- Purpose: USB/mac802154 driver for the ATUSB dongle family, bridging USB vendor requests to AT86RF register/frame operations and managing RX/TX URBs.
- Important symbols/config: `struct atusb`; RX URB pools via `idle_urbs`/`rx_urbs`; TX sequencing with `tx_ack_seq` and `atusb_tx_done`; firmware/hardware identification via `atusb_get_and_show_revision`, `atusb_get_and_conf_chip`; chip-specific behavior through `struct atusb_chip_data`; mac802154 ops in `atusb_ops`.
- Dependencies/integration: depends on USB control/bulk URBs, `atusb.h` protocol definitions, `at86rf230.h` register constants, and mac802154/cfg802154 APIs. It delegates chip-specific channel/power behavior to `atusb_chip_data` implementations for ATUSB and HULUSB variants.
- Risks: most USB control writes ignore immediate return values and rely on the sticky `atusb->err` path, which delays error surfacing and can hide which request failed. RX path multiplexes TX-completion notifications and received frames by packet length conventions, so malformed firmware output can confuse state. TX completion matching is sequence-based and explicitly documents stray-completion edge cases.
- Study notes: understand it in layers: USB transport helpers, URB lifecycle, mac802154 ops, then firmware/chip discovery. Compared with `at86rf230.c`, this driver moves radio register access into USB vendor commands instead of SPI/regmap.
