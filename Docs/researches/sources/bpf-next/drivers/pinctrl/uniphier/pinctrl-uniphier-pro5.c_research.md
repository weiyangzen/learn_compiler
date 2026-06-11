# Research: sources/bpf-next/drivers/pinctrl/uniphier/pinctrl-uniphier-pro5.c

Source group: `group-003069-859d64f5c301`
Grouped report: `Docs/researches/groups/group-003069-859d64f5c301_research.md`

## `sources/bpf-next/drivers/pinctrl/uniphier/pinctrl-uniphier-pro5.c`
Purpose: SoC-specific UniPhier PRO5 pinctrl description and platform-driver glue. The file is almost entirely declarative: pin metadata, mux groups, function-to-group mappings, GPIO mux behavior, and `of_match`/probe wiring.

Important symbols/configuration: `uniphier_pro5_pins[]` defines 256 pins with packed IE/drive/pull attributes via `UNIPHIER_PINCTRL_PIN`. Peripheral groups such as `emmc`, `i2c*`, `nand`, `pcie`, `sd`, `spi*`, `system_bus*`, `uart*`, `usb*`, and `gpio_range` map pins to mux values. `uniphier_pro5_get_gpio_muxval()` returns GPIO mux `14` for XIRQ GPIO offsets 120..141 and `15` otherwise. `uniphier_pro5_pindata` sets `UNIPHIER_PINCTRL_CAPS_DBGMUX_SEPARATE`.

Dependencies/integration: Depends on the generic UniPhier core in `pinctrl-uniphier.h` and the unseen `uniphier_pinctrl_probe()` / PM ops implementation. Integrated through DT compatible `socionext,uniphier-pro5-pinctrl` and `builtin_platform_driver`.

Risks/study notes: Large table-driven file, so correctness is dominated by table accuracy. Several pins use fixed drive settings or `-1` control indices, meaning the core must treat them as non-programmable. `gpio_range_pins[]` is a nontrivial logical GPIO ordering layer worth checking against hardware docs when debugging GPIO numbering or XIRQ aliasing.
