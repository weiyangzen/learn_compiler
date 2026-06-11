# Research: sources/bpf-next/drivers/watchdog/imx_sc_wdt.c

Source group: `group-003514-f975d0ddfe88`
Grouped report: `Docs/researches/groups/group-003514-f975d0ddfe88_research.md`

## `sources/bpf-next/drivers/watchdog/imx_sc_wdt.c`
- Purpose/integration: i.MX system-controller-backed watchdog front-end; Linux talks to SC firmware using SMC calls instead of programming local watchdog registers.
- Key symbols/dependencies: Operations map to `IMX_SIP_TIMER_*` SMC subcommands for start/stop/ping/set timeout/pretimeout; pretimeout delivery is wired through SCU IRQ notifier registration (`imx_scu_irq_group_enable`, `imx_scu_irq_register_notifier`).
- Risks/study notes: Running-state detection is side-effectful (`imx_sc_wdt_is_running()` tries `START_WDOG` and conditionally undoes it); pretimeout semantics are firmware-specific, including conversion from Linux pretimeout to firmware “time remaining”; the driver mutates the global `imx_sc_wdt_info.options` when pretimeout registration succeeds.
