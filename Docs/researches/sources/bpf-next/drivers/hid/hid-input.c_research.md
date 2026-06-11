# Research: sources/bpf-next/drivers/hid/hid-input.c

Source group: `group-001860-eb86d6ddcf71`
Grouped report: `Docs/researches/groups/group-001860-eb86d6ddcf71_research.md`

## `sources/bpf-next/drivers/hid/hid-input.c`
- Purpose: generic HID core bridge from parsed HID reports/usages to Linux input events, plus helper paths for LEDs, batteries, resolution multipliers, key remapping, and report-driven event dispatch.
- Important symbols: `hid_keyboard[]` and `hid_hat_to_axis[]` hardcode common usage translations; `hidinput_calc_abs_res()` is exported and computes ABS resolution from HID logical/physical units; `hidinput_configure_usage()` is the main mapping switch; `hidinput_hid_event()` is the main runtime event translator; `hidinput_connect()/disconnect()/reset_resume()` manage per-device input registration and resume-time reprogramming.
- Configuration/hooks: honors many HID core/driver hooks and quirks, notably `driver->input_mapping`, `input_mapped`, `feature_mapping`, `input_configured`, plus quirks like duplicate-usage incrementing, bad-pad axis fixup, X/Y invert, no input sync, skip output reports, and multi-input/per-application splitting.
- Dependencies: HID core report/field/usage structures, Linux input subsystem, optional `CONFIG_HID_BATTERY_STRENGTH` power-supply registration/querying, workqueue-based LED output, and exported helpers used by other HID drivers.
- Integration role: this is the subsystem’s default mapper; most vendor drivers in this directory either rely on it entirely or override small pieces via callbacks and descriptor fixups.
- Risks: mapping is table/switch heavy and sensitive to HID usage constants; duplicate usages are dropped unless a quirk is set; battery support depends on device-specific quirk tables and raw-report behavior; several paths depend on report descriptor sanity (`report_count`, units, min/max, slot tagging).
- Study notes: the stylus/tool-state logic around `HID_DG_ERASER`, `INVERT`, `INRANGE`, `TIPSWITCH`, and `TIPPRESSURE` is a distinct state machine; `hidinput_change_resolution_multipliers()` actively rewrites feature reports; KUnit coverage is conditionally included via `hid-input-test.c`.
