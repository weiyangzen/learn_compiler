# Research: sources/bpf-next/drivers/net/wireless/realtek/rtw88/Kconfig

Source group: `group-002880-4694711edff0`
Grouped report: `Docs/researches/groups/group-002880-4694711edff0_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtw88/Kconfig`
- Purpose: Kconfig entry point for the newer `rtw88` driver family, exposing the top-level menu, internal component symbols, chipset symbols, bus frontends, and optional debug/LED support.
- Important configuration structure: `RTW88` is the user-visible umbrella; `RTW88_CORE`, `RTW88_PCI`, `RTW88_SDIO`, `RTW88_USB` are internal building blocks; chip-family symbols (`RTW88_8822B`, `RTW88_8723X`, `RTW88_88XXA`, etc.) are selected by concrete device modules like `RTW88_8822BE` or `RTW88_8812AU`.
- Dependencies: bus modules depend on `PCI`, `MMC`, or `USB`; `RTW88_CORE` selects `WANT_DEV_COREDUMP`; `RTW88_LEDS` depends on `LEDS_CLASS=y || LEDS_CLASS=MAC80211` and defaults on.
- Integration role: this file controls which objects the Makefile will build and expresses the intended layering: shared core, shared bus code, shared chip-family code, then concrete device modules.
- Risks: most family symbols are hidden `tristate`s, so selection correctness depends on the concrete module entries; a miswired `select` would silently omit needed code. `RTW88_DEBUGFS` only depends on `RTW88_CORE` in this file, so any stronger debugfs gating must exist elsewhere.
- Study notes: map each user-visible device option to its `select` chain, then compare with the Makefile target names to understand the final module composition.
