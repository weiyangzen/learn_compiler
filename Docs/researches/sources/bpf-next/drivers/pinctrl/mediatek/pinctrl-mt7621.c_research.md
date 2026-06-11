# Research: sources/bpf-next/drivers/pinctrl/mediatek/pinctrl-mt7621.c

Source group: `group-003002-e202e13aaa07`
Grouped report: `Docs/researches/groups/group-003002-e202e13aaa07_research.md`

## `sources/bpf-next/drivers/pinctrl/mediatek/pinctrl-mt7621.c`
Purpose: MT7621 pinmux description for the MTMIPS pinctrl subsystem.

Important symbols/configuration: defines mode bits for UART1, I2C, UART2/3 shared modes, JTAG, watchdog, PCIe reset/refclk, MDIO, RGMII, SPI, and SDHCI. Function arrays describe alternate uses such as `uart3/i2s/spdif3`, `uart2/pcm/spdif2`, `spi/nand1`, and `sdhci/nand2`. `mt7621_pinmux_data[]` uses `GRP_G` where a GPIO fallback or multi-value selector exists.

Dependencies: `pinctrl-mtmips.h` for mux data structures/macros and initialization, plus standard Linux platform/OF/module headers.

Integration role: OF-matched platform driver (`"ralink,mt7621-pinctrl"` and `"ralink,rt2880-pinmux"`) whose probe delegates to `mtmips_pinctrl_init()` with the local mux table.

Risks: shared groups mean feature conflicts are resolved purely by mode selection; choosing one function disables the others on the same pins. The driver is table-driven and does not validate board-level exclusivity beyond what the mode bits encode.

Study notes: compare with MT7620 to understand the MTMIPS pattern: define selector constants, list per-group alternates, then hand a static group table to the common MTMIPS init path.
