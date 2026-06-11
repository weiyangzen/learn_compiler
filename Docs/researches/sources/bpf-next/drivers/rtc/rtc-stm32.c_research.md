# Research: sources/bpf-next/drivers/rtc/rtc-stm32.c

Source group: `group-003149-fc224202e5a8`
Grouped report: `Docs/researches/groups/group-003149-fc224202e5a8_research.md`

## `sources/bpf-next/drivers/rtc/rtc-stm32.c`
- Purpose/integration: full-featured STM32 RTC driver family with SoC-specific register layouts, alarm IRQs, backup-domain coordination, optional LSCO/alarm pinctrl exposure, and RIF access checks on newer parts.
- Key symbols/deps: `stm32_rtc_data` tables describe per-SoC register offsets/quirks; `stm32_rtc_init()` computes prescalers from `rtc_ck`; WPR unlock/lock plus `enter_init_mode()/wait_sync()` gate safe calendar writes; custom pinctrl/pinmux actions expose LSCO and alarm-out; depends on clocks, syscon/regmap, wake IRQ, pinctrl, RTC core.
- Risks/study notes: this file carries the most policy and hardware variation in the set; alarm validity is intentionally limited to “upcoming month” because hardware lacks full month/year matching, and secure/RIF configuration can make the device inaccessible at probe time.
