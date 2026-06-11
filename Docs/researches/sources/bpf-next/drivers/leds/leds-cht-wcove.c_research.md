# Research: sources/bpf-next/drivers/leds/leds-cht-wcove.c

Source group: `group-002064-a03fe3eb98d5`
Grouped report: `Docs/researches/groups/group-002064-a03fe3eb98d5_research.md`

## `sources/bpf-next/drivers/leds/leds-cht-wcove.c`
- Purpose: PMIC LED driver for Intel Cherry Trail Whiskey Cove, exposing charge and indicator LEDs with brightness, blink, and breathing-pattern support.
- Important symbols/config: per-LED register tables in `cht_wc_led_regs[]`, hardware effects via `CHT_WC_LED_EFF_*`, model-specific default charging trigger selection, and full register save/restore across suspend/remove.
- Integration/risks/study notes: uses parent PMIC `regmap` and platform model data from `intel_soc_pmic`. Hardware blink/breathe only supports four coarse frequencies; unsupported periods force software fallback by zeroing delays and returning `-EINVAL`.
