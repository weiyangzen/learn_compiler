# Research: sources/bpf-next/drivers/gpu/drm/bridge/analogix/analogix_dp_core.c

Source group: `group-001614-27c4170704da`
Grouped report: `Docs/researches/groups/group-001614-27c4170704da_research.md`

## `sources/bpf-next/drivers/gpu/drm/bridge/analogix/analogix_dp_core.c`
- Purpose: generic MMIO-based Analogix DP core driver handling bridge lifecycle, link training, AUX, HPD, PSR, runtime PM, and connector exposure for SoC integrations.
- Important symbols/configuration: `struct analogix_dp_device` flows through `analogix_dp_probe()/bind()/unbind()/resume()/suspend()`, link training state machine helpers, PSR helpers, atomic bridge hooks, and AUX callbacks.
- Dependencies: DRM bridge/connector/panel/EDID/DP helpers, runtime PM, PHY/clock APIs, and low-level register helpers from `analogix_dp_reg.c`.
- Integration role: platform-specific wrappers provide `analogix_dp_plat_data`; this file turns that into a usable eDP/DP bridge with AUX and optional panel support.
- Risks: `analogix_dp_commit()` unconditionally calls `drm_panel_disable()/enable()` even though other paths allow operation without a panel; fast link training verification is compiled out by `static const bool verify_fast_training`; hardware support is limited to legacy DP link rates up to 5.4 Gbps.
- Study notes: the training flow is conventional DP 1.1/1.2 clock-recovery/equalizer logic, while PSR is layered on top of the same AUX path and atomic bridge transitions.
