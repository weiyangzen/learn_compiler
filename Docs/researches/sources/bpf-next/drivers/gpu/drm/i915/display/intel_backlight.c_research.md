# Research: sources/bpf-next/drivers/gpu/drm/i915/display/intel_backlight.c

Source group: `group-001647-b91224bedd7e`
Grouped report: `Docs/researches/groups/group-001647-b91224bedd7e_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_backlight.c`
- Purpose: unified backlight control layer for many Intel display generations and panel interfaces. It handles scaling between user brightness, logical panel brightness, and raw PWM duty, plus enable/disable/setup for native PWM, external PWM, DSI DCS, and eDP AUX cases.
- Important symbols/configuration: generic scaling helpers (`scale()`, `clamp_user_to_hw()`, `scale_hw_to_user()`), inversion helpers (`intel_backlight_invert_pwm_level()`, `intel_backlight_level_to_pwm()/from_pwm()`), panel state mutators (`intel_backlight_enable()/disable()/update()/setup()`), optional backlight class device registration, and the per-platform `intel_panel_bl_funcs` tables chosen by `intel_backlight_init_funcs()`.
- Dependencies: panel state in `intel_connector->panel.backlight`, MMIO via `intel_de_*`, VBT-derived config from `panel.vbt.backlight.*`, PWM subsystem APIs, ACPI video policy, DSI/AUX backlight backends, and DRM connector/CRTC state and RPM locking.
- Integration role: this is the main bridge from detected panel capabilities to actual brightness control. `intel_backlight_init_funcs()` selects a backend, `setup()` reads initial hardware/VBT state, runtime helpers expose ACPI/class-device control, and atomic enable/update paths synchronize brightness with modesets.
- Risks: brightness scaling and inversion are subtle because there are three domains (`user`, `hw level`, `PWM duty`); some setups depend on current pipe/CRTC being valid; VBT values can be bogus and are partially clamped; there are many platform-specific enable sequences with ordering dependencies on PWM enable bits and utility pins.
- Study notes: separate “backend PWM engine selection” from “frontend brightness scaling.” The key abstraction is `panel->backlight.funcs` vs. `panel->backlight.pwm_funcs`: the former is the exposed backlight implementation, often wrapping raw PWM functions with inversion/scaling.
