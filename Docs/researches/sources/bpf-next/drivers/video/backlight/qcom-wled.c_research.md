# Research: sources/bpf-next/drivers/video/backlight/qcom-wled.c

Source group: `group-003476-9a2bde1f6ae6`
Grouped report: `Docs/researches/groups/group-003476-9a2bde1f6ae6_research.md`

## `sources/bpf-next/drivers/video/backlight/qcom-wled.c`
Purpose: Qualcomm WLED backlight driver for hardware generations 3, 4, and 5, with per-version register layouts, DT-driven configuration, fault IRQ handling, and automatic string detection. The central runtime path is `wled_update_status()`, which writes brightness, toggles sync, and enables/disables the module under a mutex.

Important symbols/config: `struct wled`, `struct wled_config`, the `wled*_setup()` families, `wled_configure()`, and the `wled_set_brightness` / `wled_cabc_config` / `wled_sync_toggle` function pointers capture most of the variability. DT parsing translates human-readable values like `qcom,current-boost-limit`, `qcom,ovp-millivolt`, `qcom,current-limit-microamp`, `qcom,enabled-strings`, `qcom,modulator-sel`, and `qcom,cabc-sel` into register-field indices.

Dependencies/integration role: depends on regmap, OF resource address parsing, delayed work, threaded IRQs, and the backlight class. Match data encodes the WLED version; setup then configures register defaults, brightness width, sink routing, CABC, short protection, and optional automatic string detection based on OVP fault handling.

Risks/study notes: `wled_probe()` never stores driver data with `platform_set_drvdata()`, but `wled_remove()` dereferences `platform_get_drvdata(pdev)`, which is a visible lifecycle bug. `wled5_ovp_delay()` appears to branch backward on `regmap_read()` success vs. failure, using `val` on error and a fallback delay on success. More broadly, this file has a lot of stateful multi-register sequencing, so partial setup failures can leave hardware in a mixed configuration.
