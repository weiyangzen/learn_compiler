# Research: sources/bpf-next/drivers/gpu/drm/bridge/ite-it6505.c

Source group: `group-001616-178be53bb437`
Grouped report: `Docs/researches/groups/group-001616-178be53bb437_research.md`

## `sources/bpf-next/drivers/gpu/drm/bridge/ite-it6505.c`
A large, full-featured ITE IT6505 DisplayPort transmitter driver. It combines DRM bridge functions, a DRM DP AUX adapter, EDID over AUX/I2C, link training (auto and step-training fallback), HDCP 1.x authentication, audio transport and HDMI-codec glue, runtime PM, extcon-based Type-C orientation/presence handling, and debugfs.

Important symbols and configuration: `struct it6505` is the central state carrier, with AUX, bridge, DPCD cache, link/audio/HDCP state, workqueues, extcon, regulators/GPIO power controls, cached EDID, and debugfs. Regmap is banked over `REG_BANK_SEL`. AUX flows are split between native DP transactions (`it6505_aux_operation`, `it6505_aux_do_transfer`) and special I2C-over-AUX user-mode transactions (`it6505_aux_i2c_operation`). Link training logic spans capability parsing (`it6505_parse_link_capabilities()`), hardware setup, auto-train (`it6505_link_start_auto_train()`), and detailed clock-recovery/equalization step training (`it6505_step_cr_train`, `it6505_step_eq_train`). HDCP support includes BKSV validation, repeater KSV-list SHA1 verification, CP_IRQ processing, and delayed retry work. Audio setup programs IEC958 status, I2S/SPDIF formatting, source enables, and audio infoframes. Debugfs exposes received timing, forced power toggling, and “driver hold” mode.

Dependencies and integration: relies on DRM DP helpers, extcon for cable/orientation events, runtime PM, threaded IRQs, HDMI codec callbacks, regulators, reset GPIO, and OF endpoint properties for `data-lanes`, `link-frequencies`, optional `afe-setting`, and lane-swap policy. The bridge type is DisplayPort with detect/EDID/HPD ops, and AUX is registered on bridge attach.

Risks and study notes: this file has a lot of asynchronous state transitions across IRQs, workqueues, extcon callbacks, runtime PM, and AUX transactions, so race analysis matters. Many operations silently assume `powered == true`; helper read/write/set_bits guard that, but callers still mix PM and IRQ contexts. EDID is cached until HPD/extcon changes or suspend; stale cache handling is explicit but easy to miss. HDCP, step-training, and debug/hold modes add vendor-specific complexity beyond the normal bridge path, so the best study approach is to trace lifecycles separately: power/HPD, AUX/EDID, video training, audio, then HDCP.
