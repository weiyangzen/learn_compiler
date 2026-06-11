# Research: sources/bpf-next/drivers/mfd/wm8400-core.c

Source group: `group-002298-5c39d5f5ee8e`
Grouped report: `Docs/researches/groups/group-002298-5c39d5f5ee8e_research.md`

## `sources/bpf-next/drivers/mfd/wm8400-core.c`
- Purpose: compact core/I2C driver for WM8400, mainly to validate the device and register its codec child.
- Important symbols/config: `wm8400_volatile()` marks only interrupt/shutdown status registers volatile; `wm8400_init()` checks `WM8400_RESET_ID == 0x6172`, reads revision from `WM8400_ID`, registers one `wm8400-codec` MFD child, and runs optional `platform_init`; `wm8400_regmap_config` uses 8-bit regs, 16-bit values, maple cache, and only a volatility callback; `wm8400_reset_codec_reg_cache()` reinitializes the regcache.
- Dependencies/integration: uses regmap plus `devm_mfd_add_devices()`; child registration passes the current `struct wm8400` contents as platform data to the codec cell.
- Risks: no readable/writeable restrictions are defined in the visible regmap config; the codec child gets copied platform data rather than a shared live parent struct; no PM/remove hooks are visible; I2C support is compiled conditionally.
- Study notes: this is much narrower than the WM831x/WM8350 cores: it acts mostly as an ID gate and codec-child registrar, not a broad MFD subsystem hub.
