# Research: sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192ce/led.c

Source group: `group-002865-23b64b7100a4`
Grouped report: `Docs/researches/groups/group-002865-23b64b7100a4_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192ce/led.c`
- Purpose: simple LED GPIO/MMIO control for rtl8192ce.
- Important symbols: `rtl92ce_sw_led_on()` and `rtl92ce_sw_led_off()` manipulate `REG_LEDCFG2`; `rtl92ce_led_control()` filters actions during RF-off states and routes to `_rtl92ce_sw_led_control()`.
- Dependencies: `rtl_priv->ledctl` for LED pin selection and open-drain behavior, and `rtl_ps_ctl` for RF-off reason gating.
- Integration role: registered as `led_control` in `rtl_hal_ops`; used by init, link-state changes, and RF power state changes.
- Risks: only a subset of `enum led_ctl_mode` is acted on; invalid pins/actions mostly log and continue; behavior is tightly register-layout-specific.
- Study notes: LED0 is the main path; LED1/GPI00 are minimally handled.
