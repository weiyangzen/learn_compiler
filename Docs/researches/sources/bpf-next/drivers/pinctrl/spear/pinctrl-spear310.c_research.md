# Research: sources/bpf-next/drivers/pinctrl/spear/pinctrl-spear310.c

Source group: `group-003059-502c3b2678d1`
Grouped report: `Docs/researches/groups/group-003059-502c3b2678d1_research.md`

## `sources/bpf-next/drivers/pinctrl/spear/pinctrl-spear310.c`
- Purpose: SPEAr310 pinmux tables layered on top of the common SPEAr3xx definitions, adding EMI chip selects, extra UARTs, FSMC, RS485, and TDM routing through a single `PMX_CONFIG_REG`.
- Important symbols/config: Each group is simple: a pin list plus one `spear_muxreg` clearing the conflicting function mask (`PMX_FIRDA_MASK`, `PMX_TIMER_0_1_MASK`, `PMX_UART0_MODEM_MASK`, `PMX_SSP_CS_MASK`, `PMX_MII_MASK`). No separate mode matrix is used.
- Dependencies/integration: Reuses `spear3xx_machdata`, `SPEAR3XX_COMMON_*`, and the common GPIO pingroups from `pinctrl-spear3xx.c`; probe updates the shared machdata arrays, calls `pmx_init_addr()` and `pmx_init_gpio_pingroup_addr()`, sets `modes_supported = false`, then delegates to `spear_pinctrl_probe()`.
- Risks/study notes: The data is straightforward, but two function/group name mismatches are visible: `rs485_0_grps[] = { "rs485_0" }` and `rs485_1_grps[] = { "rs485_1" }` do not match pingroup names `"rs485_0_grp"`/`"rs485_1_grp"`. That is the main thing to verify if tracing non-working function lookup.
