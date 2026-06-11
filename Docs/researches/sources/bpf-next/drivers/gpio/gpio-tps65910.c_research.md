# Research: sources/bpf-next/drivers/gpio/gpio-tps65910.c

Source group: `group-001314-43bc9a23caec`
Grouped report: `Docs/researches/groups/group-001314-43bc9a23caec_research.md`

## `sources/bpf-next/drivers/gpio/gpio-tps65910.c`
- Purpose: TPS65910/TPS65911 GPIO driver with optional DT-configured sleep behavior.
- Important symbols/config: chip-specific `ngpio` selection, per-line register `TPS65910_GPIO0 + offset`, DT parser for `ti,en-gpio-sleep`, optional base from platform data.
- Dependencies/integration: child platform driver over parent TPS65910 MFD regmap and optional OF node.
- Risks/study notes: `tps65910_gpio_get()` does not check the `regmap_read()` return before using `val`; sleep-bit initialization is best-effort and only warns on failures.
