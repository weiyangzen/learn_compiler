# Research: sources/bpf-next/drivers/pinctrl/spear/pinctrl-spear320.c

Source group: `group-003059-502c3b2678d1`
Grouped report: `Docs/researches/groups/group-003059-502c3b2678d1_research.md`

## `sources/bpf-next/drivers/pinctrl/spear/pinctrl-spear320.c`
- Purpose: SPEAr320 pinmux driver for the most complex SPEAr3xx variant here. It mixes global operating modes (`AUTO_NET_*`, `AUTO_EXP_MODE`, `SMALL_PRINTERS_MODE`, `EXTENDED_MODE`) with a large second-stage per-pad selector matrix (`IP_SEL_PAD_*`, `IP_SEL_MIX_PAD_REG`, `EXT_CTRL_REG`).
- Important symbols/config: `spear320_pmx_modes[]` programs `MODE_CONFIG_REG`/`MODE_EXT_CONFIG_REG`; extended muxing uses dense per-pad encodings such as `PMX_UART3_PL_94_95_VAL`, port selectors such as `PMX_UART3_PORT_SEL_MASK`, and MAC/FSMC control in `EXT_CTRL_REG`. Many functions expose multiple alternative pingroups, each with its own `spear_modemux` sequence.
- Dependencies/integration: Builds on `pinctrl-spear3xx.h` common groups/functions and shared `spear3xx_machdata`; probe enables mode support, installs mode tables, initializes base/gpio addresses, and uses the generic SPEAr pinctrl core for registration.
- Risks/study notes: This file is highly data-sensitive. Visible hazards include `uart1_modem_ext_2_to_7_muxreg` masking only `PMX_PL_2_3_MASK | PMX_PL_6_7_MASK` while its `.val` also includes `PMX_UART1_ENH_PL_4_5_VAL`, and `pwm0_1_pins` ordering not matching the later pingroup names (`"pwm0_1_pin_8_9_grp"` is backed by `{37, 38}`, while `"pwm0_1_pin_30_31_grp"` is backed by `{8, 9}`). When studying behavior, follow both the pin array and the exact group object, not just the group name.
