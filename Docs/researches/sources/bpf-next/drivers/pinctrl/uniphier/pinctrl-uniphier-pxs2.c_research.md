# Research: sources/bpf-next/drivers/pinctrl/uniphier/pinctrl-uniphier-pxs2.c

Source group: `group-003069-859d64f5c301`
Grouped report: `Docs/researches/groups/group-003069-859d64f5c301_research.md`

## `sources/bpf-next/drivers/pinctrl/uniphier/pinctrl-uniphier-pxs2.c`
Purpose: PXS2 SoC pinctrl database plus probe/DT registration. It enumerates pins and the mux topology for audio, storage, Ethernet, serial, USB, and GPIO exposure.

Important symbols/configuration: `uniphier_pxs2_pins[]` mixes programmable and fixed-drive/fixed-input pins. Functional groups cover audio input/output paths (`ain*`, `aout*`, IEC variants), `emmc`, three Ethernet modes (`ether_mii`, `ether_rgmii`, `ether_rmii`), `i2c*`, `nand`, `sd`, `spi*`, `system_bus`, `uart*`, `usb*`, and two GPIO ranges. `uniphier_pxs2_get_gpio_muxval()` returns `14` for GPIO offsets 120..143 (commented as XIRQ aliases) and `15` otherwise. `caps = 0`.

Dependencies/integration: Same UniPhier core dependency pattern as other SoC files. Registered for `socionext,uniphier-pxs2-pinctrl` using `builtin_platform_driver`.

Risks/study notes: Many alternate functions reuse the same pins with different mux values, especially audio, UART, and USB-device IRQ pins, so DT conflicts are easy to create. The GPIO/XIRQ alias comment is important: GPIO numbering is not a direct pin-number mirror. No special capability flags means this SoC uses baseline core behavior.
