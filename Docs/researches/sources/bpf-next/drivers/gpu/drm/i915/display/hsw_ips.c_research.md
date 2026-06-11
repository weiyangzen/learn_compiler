# Research: sources/bpf-next/drivers/gpu/drm/i915/display/hsw_ips.c

Source group: `group-001645-a16cea71a28b`
Grouped report: `Docs/researches/groups/group-001645-a16cea71a28b_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/hsw_ips.c`
- Purpose: manages Haswell/Broadwell IPS (panel self-refresh-like power saving feature named IPS here) enable/disable policy, state tracking, config computation, and debugfs exposure.
- Important symbols/configuration: `hsw_ips_enable()`, `hsw_ips_disable()`, `hsw_ips_pre_update()/post_update()`, `hsw_crtc_supports_ips()`, `hsw_ips_min_cdclk()`, `hsw_ips_compute_config()`, `hsw_ips_get_config()`, and debugfs nodes `i915_ips_false_color` / `i915_ips_status`.
- Dependencies: display register access, PCODE mailbox writes on Broadwell, atomic CRTC state helpers, color/gamma state checks, RPM/debugfs, and platform capability macros.
- Integration role: hooks into the atomic update flow so IPS is disabled before risky state changes and re-enabled afterward; also participates in mode validation by computing IPS eligibility from bpp, cdclk, active planes, CRC use, and kernel parameter state.
- Risks: behavior differs materially between Haswell and Broadwell because Broadwell IPS state is not reliably readable; comments document specific workarounds around split gamma and PCODE timing; enabling requires an already-active non-cursor plane and vblank timing assumptions.
- Study notes: key policy point is that `ips_enabled` in the CRTC state is both a desired-state decision and, on some platforms, a synthetic reconstruction of hardware state rather than a direct register read.
