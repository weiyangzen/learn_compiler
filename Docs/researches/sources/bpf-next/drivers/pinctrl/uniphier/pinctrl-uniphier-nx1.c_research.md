# Research: sources/bpf-next/drivers/pinctrl/uniphier/pinctrl-uniphier-nx1.c

Source group: `group-003068-bc99b8ebc9d5`
Grouped report: `Docs/researches/groups/group-003068-bc99b8ebc9d5_research.md`

## `sources/bpf-next/drivers/pinctrl/uniphier/pinctrl-uniphier-nx1.c`

- Purpose: NX1 SoC pinctrl table for a smaller, cleaner pin set centered on SD/eMMC, Ethernet, UART/SPI/I2C, GPIO, USB, and six external IRQs.
- Important symbols/configuration: `uniphier_nx1_pins[]` uses `UNIPHIER_PIN_DRV_3BIT` for many GPIO/UART/SPI/USB pins and `UNIPHIER_PIN_DRV_2BIT` for SD/eMMC/Ethernet data pins; `uniphier_nx1_pindata` sets `.caps = UNIPHIER_PINCTRL_CAPS_PERPIN_IECTRL`.
- Dependencies: same shared core path; fixed-I2C and HDMI-DDC pins rely on the core’s fixed-drive/fixed-pull handling instead of writable drive/pull registers.
- Integration role: declares function groups for `emmc`, `ether_rgmii/rmii`, `i2c0-6`, `sd`, `spi0/1`, `uart0-3`, and `usb0/1`; GPIO exposure is split into five ranges, including one range for ordinary PORT12x and another for the same pins as XIRQ0-5 aliases.
- GPIO behavior: `uniphier_nx1_get_gpio_muxval()` returns `14` for offsets `>= 120` and `15` otherwise, matching the visible design where `gpio_range4` reuses pins `58-63` as IRQ aliases.
- Risks/study notes: `emmc_muxvals[]` and `emmc_dat8_muxvals[]` are all `-1`, so those pins are treated as dedicated by the core’s mux path; that is intentional-looking but worth remembering when comparing with SoCs that actively program eMMC mux values. The duplicated PORT/XIRQ exposure is another area where consumer code must know which logical name it wants.
