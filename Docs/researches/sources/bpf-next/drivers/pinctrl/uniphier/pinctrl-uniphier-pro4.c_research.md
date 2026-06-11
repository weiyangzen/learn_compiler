# Research: sources/bpf-next/drivers/pinctrl/uniphier/pinctrl-uniphier-pro4.c

Source group: `group-003068-bc99b8ebc9d5`
Grouped report: `Docs/researches/groups/group-003068-bc99b8ebc9d5_research.md`

## `sources/bpf-next/drivers/pinctrl/uniphier/pinctrl-uniphier-pro4.c`

- Purpose: Pro4 SoC pinctrl description for a very large pin matrix, including system bus, NAND/eMMC/SD/SD1, multiple Ethernet modes, many multimedia/video/audio pins, USB, and a broad GPIO space.
- Important symbols/configuration: `uniphier_pro4_pins[]` spans 329 named pins and mixes normal 1-bit/2-bit drive control with `DRV_NONE`, fixed4, and fixed5 pins; `uniphier_pro4_pindata` sets `.caps = UNIPHIER_PINCTRL_CAPS_DBGMUX_SEPARATE`, which makes the core use the alternate mux-register packing and `LOAD_PINMUX` strobe.
- Dependencies: strongly coupled to the core’s special DBGMUX handling in `uniphier_pmx_set_one_mux()` and suspend/resume restore path, plus the shared table-building macros from `pinctrl-uniphier.h`.
- Integration role: exposes multiple Ethernet personalities (`ether_mii`, `ether_rgmii`, `ether_rmii`, `ether_rmiib`), two SD controllers (`sd`, `sd1`), many system-bus chip-select variants, UART3 subgroups, and one large GPIO range; binds `compatible = "socionext,uniphier-pro4-pinctrl"`.
- GPIO behavior: `uniphier_pro4_get_gpio_muxval()` returns `2` for GPIO offsets `134-140` (XIRQ14-20) and `7` otherwise, showing that Pro4’s GPIO mode uses a different mux numbering scheme from LD/NX families.
- Risks/study notes: this is the clearest example of why the core separates SoC data from logic; nearly all behavior is table-driven. It also has the highest maintenance risk because pin lists, GPIO aliases, function-group strings, and mux values are all large hand-authored parallel structures, and the DBGMUX-separate cap means mux bugs can be hardware-layout-specific.
