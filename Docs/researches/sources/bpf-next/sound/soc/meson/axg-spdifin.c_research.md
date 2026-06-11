# Research: sources/bpf-next/sound/soc/meson/axg-spdifin.c

Source group: `group-004375-44c70251de79`
Grouped report: `Docs/researches/groups/group-004375-44c70251de79_research.md`

## `sources/bpf-next/sound/soc/meson/axg-spdifin.c`
- Purpose: AXG SPDIF input capture driver with mode/rate-detection programming and ALSA controls for lock rate and IEC958 status bytes.
- Important symbols: `axg_spdifin_sample_mode_config()` computes timer/threshold tables from reference clock and mode-rate table; `axg_spdifin_get_rate()` derives current lock rate from status bits; custom kcontrols expose capture switch, source A/B, mask, and status.
- Dependencies/integration: Standalone regmap component, using `pclk` and `refclk`, with rates generated from `mode_rates` in SoC config.
- Risks/study notes: The large comment documents unreliable mode-change IRQ behavior and unstable no-signal detection; this driver intentionally does not try to enforce requested sample rate against detected lock. Any future auto-stop/autonotify work must solve that reliability gap first.
