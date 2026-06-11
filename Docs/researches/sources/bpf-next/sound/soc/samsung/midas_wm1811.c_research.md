# Research: sources/bpf-next/sound/soc/samsung/midas_wm1811.c

Source group: `group-004382-9736b41d1cac`
Grouped report: `Docs/researches/groups/group-004382-9736b41d1cac_research.md`

## `sources/bpf-next/sound/soc/samsung/midas_wm1811.c`
Purpose: Midas machine driver for WM1811/WM8994 with HiFi/voice/Bluetooth links, FLL1 lifecycle management, GPIO/IIO-based headset detection, and optional FM/lineout switching. Key symbols: `struct midas_priv`, `midas_start_fll1()/stop_fll1()`, `headset_jack_check()/headset_key_check()`, `midas_set_bias_level()`, `midas_late_probe()`, and `midas_probe()`. Dependencies/integration: DT supplies routing, CPU/codec phandles, optional FM/lineout/headset GPIOs, ADC thresholds, and regulators via DAPM supplies; registers a local component exposing extra DAIs. Risks/study notes: global/static threshold zone arrays are mutated from DT at probe time; card and DAI-link structures are also static, so multi-instance safety is weak; jack/button classification depends on DT voltage thresholds being monotonic and correct.
