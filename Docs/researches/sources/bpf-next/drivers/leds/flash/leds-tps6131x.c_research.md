# Research: sources/bpf-next/drivers/leds/flash/leds-tps6131x.c

Source group: `group-002064-a03fe3eb98d5`
Grouped report: `Docs/researches/groups/group-002064-a03fe3eb98d5_research.md`

## `sources/bpf-next/drivers/leds/flash/leds-tps6131x.c`
- Purpose: Flash/torch driver for TI `TPS61310/TPS61311`, mapping one composite LED node onto up to three hardware channels and optionally exporting a V4L2 flash device.
- Important symbols/config: register field macros for `REG_0..REG_7`, `tps6131x_timer_configs[]` for discrete flash timeout mapping, `torch_refresh_work` to keep torch mode alive under the 13s watchdog, and `chan1_en/chan2_en/chan3_en` plus per-mode current-step calculations.
- Integration/risks/study notes: depends on `regmap`, optional reset GPIO, LED flash core, and `v4l2_flash`; `tps6131x_parse_node()` validates `led-sources`, current limits, and timeout properties. Study the shared-register locking around `REG_0..REG_3`, the channel-current distribution logic, and the fact that only the first child LED node is consumed.
