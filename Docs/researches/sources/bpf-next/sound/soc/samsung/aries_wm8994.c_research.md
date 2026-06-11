# Research: sources/bpf-next/sound/soc/samsung/aries_wm8994.c

Source group: `group-004382-9736b41d1cac`
Grouped report: `Docs/researches/groups/group-004382-9736b41d1cac_research.md`

## `sources/bpf-next/sound/soc/samsung/aries_wm8994.c`
Purpose: Aries/Fascinate4G machine driver wiring Samsung I2S plus WM8994, modem, Bluetooth, headset detection, and dock line-out. Key symbols: `struct aries_wm8994_variant/data`, `headset_det_irq_thread()`, `aries_hw_params()/hw_free()`, `aries_baseband_init()`, `aries_late_probe()`, and the three `aries_dai[]` links. Dependencies/integration: uses extcon, GPIO, IIO ADC, regulators, WM8994 codec APIs, Samsung I2S DAI names, and DT child nodes `cpu`/`codec`. Risks/study notes: several resources are global/static (`aries_dock`, `aries_headset`, notifier block), so multi-instance assumptions are weak; headset type detection depends on ADC voltage windows and manual micbias toggling.
