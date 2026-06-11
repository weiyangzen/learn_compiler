# Research: sources/bpf-next/drivers/input/keyboard/imx_sc_key.c

Source group: `group-002019-b4d48174d74e`
Grouped report: `Docs/researches/groups/group-002019-b4d48174d74e_research.md`

## `sources/bpf-next/drivers/input/keyboard/imx_sc_key.c`
- Purpose: power-key style driver using NXP SCU firmware RPC/interrupts to expose one key through Linux input.
- Important symbols/config: delayed work `check_work` polls SCU RPC `IMX_SC_MISC_FUNC_GET_BUTTON_STATUS`; notifier `imx_sc_key_notify()` schedules debounce on `SC_IRQ_BUTTON` within `SC_IRQ_GROUP_WAKE`; `linux,keycodes` DT property is mandatory.
- Dependencies/integration: depends on SCU IPC handle, SCU IRQ notifier/group enable APIs, and PM wakeup notification; input device is simple `BUS_HOST` single-key device.
- Risks/study notes: only first byte of `msg.state` is trusted because firmware may dirty upper bytes; press events arrive via interrupt but releases depend on repeated polling, so firmware latency affects perceived repeat/release timing.
