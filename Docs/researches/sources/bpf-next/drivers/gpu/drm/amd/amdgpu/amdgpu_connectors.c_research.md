# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_connectors.c

Source group: `group-001321-4f3e2903f879`
Grouped report: `Docs/researches/groups/group-001321-4f3e2903f879_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_connectors.c`
Purpose: DRM connector implementation for legacy/AtomBIOS-driven AMDGPU display paths. It owns hotplug handling, EDID/DDC probing, mode enumeration/validation, connector property updates, and connector object construction for VGA/DVI/HDMI/DP/eDP/LVDS.

Important symbols/configuration:
- `amdgpu_connector_hotplug()` retrains DP links on HPD changes when sink remains DP and DPCD/link training conditions require it.
- `amdgpu_connector_get_monitor_bpc()` derives sink bit depth from EDID/VBIOS/panel flags, clamps HDMI deep color by ASIC limits, TMDS clock limits, and module param `amdgpu_deep_color`.
- Detection paths are connector-specific: `*_lvds_detect`, `*_vga_detect`, `*_dvi_detect`, `*_dp_detect`.
- Mode sources are EDID/DDC, hardcoded BIOS EDID, native panel mode copies/CVT approximations, plus `amdgpu_connector_add_common_modes()` for scaled LCD modes.
- Property handlers: `amdgpu_connector_set_property()` and `amdgpu_connector_set_lcd_property()` update coherent mode, audio, dithering, underscan, load detect, and scaling.
- `amdgpu_connector_add()` is the main factory. It selects DRM connector funcs/helper funcs, attaches DRM properties, marks polling strategy, initializes AUX for DP-capable DDC buses, and records shared-DDC/router topology.

Dependencies:
- DRM core/helper APIs for connectors, modes, EDID, DP AUX, mode probing, and properties.
- AMDGPU display subsystems: AtomBIOS encoder/DP helpers, HPD sensing/polarity, I2C router/bus lookup, display DDC probing.
- Runtime PM around detect paths.

Integration role:
- Sits between DRM connector abstractions and AtomBIOS-era hardware details.
- Communicates monitor state to firmware scratch registers via `amdgpu_connector_update_scratch_regs()`.
- Supplies connector objects and behavior consumed by modesetting, hotplug work, and DP AUX registration.

Risks:
- Detection logic is heavily branchy around shared DDC, DP passive adapters, bridge encoders, and forced modes; regressions are easy when changing one connector class.
- Several paths depend on cached `use_digital`, `dp_sink_type`, and `native_mode`; stale state can skew encoder choice or mode validation.
- Repeated EDID free/reload and AUX/DDC switching must stay matched with router/bridge setup.

Study notes:
- Read `amdgpu_connector_add()` first; it defines the per-connector behavior matrix.
- Then trace one detection path end to end, especially DVI and DP, since they combine HPD, DDC, load detect, and bridge handling.
- HDMI bpc logic is a good summary of policy vs hardware-limit handling.
