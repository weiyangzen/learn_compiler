# Research: sources/bpf-next/drivers/pinctrl/freescale/pinctrl-scu.c

Source group: `group-002999-144a89c5fab2`
Grouped report: `Docs/researches/groups/group-002999-144a89c5fab2_research.md`

## `sources/bpf-next/drivers/pinctrl/freescale/pinctrl-scu.c`
- Purpose: Common i.MX SCU-backed pinctrl helpers that route pin configuration through SCFW RPC instead of direct MMIO.
- Important symbols/config: RPC message structs `imx_sc_msg_req_pad_set/get`, `imx_sc_msg_resp_pad_get`, `imx_sc_msg_gpio_set_pad_wakeup`; exported helpers `imx_pinctrl_sc_ipc_init()`, `imx_pinconf_get_scu()`, `imx_pinconf_set_scu()`, `imx_pinctrl_parse_pin_scu()`.
- Dependencies/integration: depends on `linux/firmware/imx/sci.h`, a global `pinctrl_ipc_handle`, and bit definitions from `pinctrl-imx.h` such as `BM_PAD_CTL_IFMUX_ENABLE`; intended for other i.MX pinctrl drivers to call via exported GPL symbols.
- Risks: single global IPC handle implies shared initialization ordering across SCU pinctrl users; `imx_pinconf_set_scu()` treats `num_configs == 1` as a wakeup-special case and otherwise assumes exactly two configs with `WARN_ON`, so caller contract is strict.
- Study notes: visible pin parsing for SCU mode is a 3-cell format: pin ID, mux mode, config value; mux and config are combined into one RPC write.
