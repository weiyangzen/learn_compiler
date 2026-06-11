# Research: sources/bpf-next/sound/soc/mediatek/mt8186/mt8186-afe-gpio.h

Source group: `group-004366-e0cf0edb20ba`
Grouped report: `Docs/researches/groups/group-004366-e0cf0edb20ba_research.md`

## `sources/bpf-next/sound/soc/mediatek/mt8186/mt8186-afe-gpio.h`
- Purpose: small public header for the GPIO/pinctrl control layer.
- Important symbols: `mt8186_afe_gpio_init()` and `mt8186_afe_gpio_request()`.
- Dependencies: called by probe-time setup and DAPM event code.
- Integration role: exposes pin state management without leaking the internal enum or pinctrl details.
- Risks/study notes: the banner comment says `mt6833-afe-gpio.h`, which is likely copied text and a small maintenance smell rather than a functional issue.
