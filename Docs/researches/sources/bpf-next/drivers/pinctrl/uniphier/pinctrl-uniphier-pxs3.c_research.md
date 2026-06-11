# Research: sources/bpf-next/drivers/pinctrl/uniphier/pinctrl-uniphier-pxs3.c

Source group: `group-003069-859d64f5c301`
Grouped report: `Docs/researches/groups/group-003069-859d64f5c301_research.md`

## `sources/bpf-next/drivers/pinctrl/uniphier/pinctrl-uniphier-pxs3.c`
Purpose: PXS3 SoC pinctrl description with richer per-pin capabilities than earlier UniPhier variants. It defines muxing, drive/pull metadata, GPIO exposure, and driver registration.

Important symbols/configuration: `uniphier_pxs3_pins[]` uses `UNIPHIER_PIN_IECTRL_EXIST` heavily and 3-bit drive control on many pins. Groups include audio (`ain*`, `aout*`, IEC), storage (`emmc`, `nand`, `sd`), dual Ethernet instances (`ether_*`, `ether1_*`), `i2c*`, `spi*`, `system_bus`, `uart*`, and `usb*`. `uniphier_pxs3_get_gpio_muxval()` has special XIRQ handling: offsets 120..143 return mux `0` if the physical pin is 219..234, else `14`; non-XIRQ GPIOs use `15`. `uniphier_pxs3_pindata.caps = UNIPHIER_PINCTRL_CAPS_PERPIN_IECTRL`.

Dependencies/integration: Hooks into the common UniPhier pinctrl core; matched by `socionext,uniphier-pxs3-pinctrl`.

Risks/study notes: There is an apparent typo in `ain2_groups[]`: it lists `"ain1_dat4"` instead of `"ain2_dat4"`, which would misadvertise available groups for the `ain2` function. The per-pin input-enable capability means PXS3 behavior may differ from other UniPhier SoCs during pinconf operations. The GPIO mux logic suggests XIRQ lines exist both as native IRQ pads and as aliased GPIO-space objects.
