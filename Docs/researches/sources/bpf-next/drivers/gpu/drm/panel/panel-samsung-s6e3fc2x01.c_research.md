# Research: sources/bpf-next/drivers/gpu/drm/panel/panel-samsung-s6e3fc2x01.c

Source group: `group-001764-b1e02b2a38d9`
Grouped report: `Docs/researches/groups/group-001764-b1e02b2a38d9_research.md`

## `sources/bpf-next/drivers/gpu/drm/panel/panel-samsung-s6e3fc2x01.c`
- Purpose: Samsung S6E3FC2X01 AMOLED DSI driver with extensive vendor bring-up, explicit multi-level test-key handling, and DCS brightness control. It represents a modern phone-class 1080x2340 panel with three supplies.
- Important symbols/config: macros `s6e3fc2x01_test_key_on/off_lvl{1,2,3}` encode protected register domains; `s6e3fc2x01_on()` is a dense vendor sequence touching TE, CASET/PASET, ELVSS, sync parameters, power-save, and panel tuning; probe uses bulk regulators `vddio/vci/poc`, 4-lane RGB888 video burst with non-continuous clock + LPM, and a platform-style backlight with 0..1023 range.
- Dependencies/integration/risks: integrates as OF `samsung,s6e3fc2x01-ams641rw`, but the matched `.data` mode pointer is currently unused. Comments and mode configuration suggest UX-centric behavior (“keep the display on for flicker-free experience”), but there is no extra policy layer here. Like similar drivers, `mode_flags` are mutated during brightness I/O, and correctness depends on undocumented magic sequences.
