# Research: sources/bpf-next/drivers/pinctrl/sophgo/pinctrl-sg2042.c

Source group: `group-003058-a1fcb5694e2f`
Grouped report: `Docs/researches/groups/group-003058-a1fcb5694e2f_research.md`

## `sources/bpf-next/drivers/pinctrl/sophgo/pinctrl-sg2042.c`
- Purpose: SG2042 SoC-specific pin list, electrical tables, and platform-driver binding.
- Important symbols: `sg2042_get_pull_up/down`, `sg2042_oc_map`, `sg2042_vddio_cfg_ops`, `sg2042_pins`, `sg2042_pin_data`, `sg2042_pindata`.
- Dependencies: plugs into shared SG2042 ops from `pinctrl-sg2042.h` and generic `sophgo_pinctrl_probe`.
- Integration role: defines a very large pin namespace spanning LPC, PCIe sideband, SPI flash, eMMC/SDIO, RGMII, PWM/FAN, I2C/UART/SPI/JTAG/GPIO, and boot/test straps.
- Key data model: `sg2042_pin_data` assigns each pin a register offset plus per-pin flags controlling high/low halfword placement, mux suppression, output-enable suppression, and pull-encoding style.
- Electrical behavior: fixed pull values and a 16-step drive-strength map are global rather than power-domain-dependent.
- Risks: strap/test pins are exposed through the same infrastructure but marked `NO_PINMUX`/`NO_OEX_EN`; misuse from DT pinconf could still alter pull/other bits on sensitive pins.
- Study notes: many adjacent pins share the same `offset`; the low-vs-high-half selection is entirely flag-driven, so understanding paired entries is essential.
