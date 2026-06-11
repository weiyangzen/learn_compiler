# Research: sources/bpf-next/drivers/watchdog/meson_wdt.c

Source group: `group-003514-f975d0ddfe88`
Grouped report: `Docs/researches/groups/group-003514-f975d0ddfe88_research.md`

## `sources/bpf-next/drivers/watchdog/meson_wdt.c`
- Purpose/integration: Older Meson watchdog driver supporting Meson6/Meson8 variants through per-compatible masks/count units and a restart callback.
- Key symbols/dependencies: `MESON_WDT_TC` packs enable and terminal count, `MESON_WDT_RESET` is the keepalive register, and `struct meson_wdt_data` supplies the SoC-specific enable bit and count-unit scale.
- Risks/study notes: Probe unconditionally stops the watchdog before registration, unlike `meson_gxbb_wdt.c` which preserves a running watchdog; restart is an infinite loop repeatedly writing reset config and waiting for hardware reset; timeout range depends entirely on `terminal_count_mask / count_unit`.
