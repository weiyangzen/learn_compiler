# Research: sources/bpf-next/drivers/usb/chipidea/ci_hdrc_imx.c

Source group: `group-003400-8f4f75bacc63`
Grouped report: `Docs/researches/groups/group-003400-8f4f75bacc63_research.md`

## `sources/bpf-next/drivers/usb/chipidea/ci_hdrc_imx.c`
- Purpose: i.MX/S32 glue driver that prepares clocks, usbmisc coordination, PHY/pinctrl/regulator wiring, optional wake IRQ, runtime PM, and instantiates the generic `ci_hdrc` child.
- Important symbols: SoC-specific `ci_hdrc_imx_platform_flag` tables, `usbmisc_get_init_data()`, clock helpers, `ci_hdrc_imx_notify_event()`, `ci_wakeup_irq_handler()`, `ci_hdrc_imx_probe()/remove()`, PM callbacks.
- Dependencies/integration: depends on external usbmisc services declared in `ci_hdrc_imx.h`, DT match data, clock/reset/regulator/pinctrl frameworks, and `ci_hdrc_add_device()`.
- Risks/study notes: probe has a long resource ladder with multiple optional resources and cleanup branches. Wakeup behavior is split between controller suspend/resume helpers and PM callbacks; this is a good file for studying board-specific power-management policy.
