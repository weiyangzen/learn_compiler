# Research: sources/bpf-next/drivers/leds/leds-mt6323.c

Source group: `group-002066-f3d3e271288d`
Grouped report: `Docs/researches/groups/group-002066-f3d3e271288d_research.md`

## `sources/bpf-next/drivers/leds/leds-mt6323.c`
- Purpose: Mediatek PMIC LED/WLED driver supporting MT6323, MT6331, and MT6332 variants.
- Important symbols/config: extensive register-field macros for clock gating, ISINK dimming, WLED enable; per-chip tables `mt6323_registers`, `mt6331_registers`, `mt6332_registers`; hardware spec tables in `mt6323_hwspec`.
- Core behavior: for ISINK LEDs, brightness and blink are implemented by enabling clocks/channels and programming `ISINK_CON0/1/2`; for WLEDs, probe/toggle enables paired channels and shared clocks only, with brightness tracked in software.
- Integration role: platform driver matched by OF compatible, using parent `mt6397_chip->regmap`; child nodes define LED `reg` plus optional `mediatek,is-wled`.
- Dependencies: regmap, MT6397 core, OF LED child parsing, LED default-state helpers.
- Risks/study notes: WLED path does not program analog brightness registers, only on/off state; remove path loops with `for (i = 0; leds->led[i]; i++)`, which assumes dense low-index allocation; direct `mutex_init`/`mutex_destroy` used instead of devm mutex.
