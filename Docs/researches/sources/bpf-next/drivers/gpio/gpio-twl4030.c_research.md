# Research: sources/bpf-next/drivers/gpio/gpio-twl4030.c

Source group: `group-001314-43bc9a23caec`
Grouped report: `Docs/researches/groups/group-001314-43bc9a23caec_research.md`

## `sources/bpf-next/drivers/gpio/gpio-twl4030.c`
- Purpose: GPIO subchip driver for TWL4030/TPS659x0 PMICs, optionally exposing two LED outputs as extra GPIOs.
- Important symbols/config: on-demand power control in `twl_request()` / `twl_free()`, LED control through `cached_leden`, DT-derived pullup/pulldown/debounce/MMC-CD settings, optional OMAP3 WLAN-power hog/export quirk.
- Dependencies/integration: heavy use of TWL I2C/MFD helpers, legacy IRQ descriptor allocation plus `twl4030_sih_setup()`, OF match `ti,twl4030-gpio`.
- Risks/study notes: behavior differs for built-in vs module builds because IRQ dispatch is disabled when `is_module()` is true; this file mixes normal GPIO semantics with LED-open-drain semantics in one gpiochip.
